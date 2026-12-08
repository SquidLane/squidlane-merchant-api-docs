# Webhooks

Receive notifications for order updates via webhooks.

## Configuration

Set your webhook URL and tick the events you want to receive in the **Account Settings > Webhooks**
section of your SquidLane dashboard. Accounts that never chose receive `order.updated` only.

## Additional webhooks

Besides the main webhook URL, an account can add up to 20 **additional webhooks** in
**Account Settings > Webhooks > Additional webhooks**. Each one has:

- its own URL and its own **secret**, used for its `X-Signature-256` header (see
  [Signature verification](#signature-verification));
- its own list of [events](#events);
- optional **filters**. Every filter must match for the order to be sent; an empty filter lets
  every order through.
  - **Metadata**: `key=value` lines that the order `metadata` must all match exactly. For example,
    `funnel=my-funnel` sends only the orders created with `metadata.funnel = "my-funnel"`.
  - **Offers**: offer uuids; the order must contain an item from one of them.

An additional webhook can be paused, resumed, edited, deleted, or have its secret regenerated
without touching the main webhook. A test sent from an order page goes to every active webhook,
whatever its filters. The payload and the signature scheme are the same for every webhook, and
each event is delivered once to each webhook that matches it.

## How it works

Each webhook is sent as a JSON payload in a `POST` request to your configured webhook URL.

The JSON payload includes two keys:

| Key | Type | Description |
|-----|------|-------------|
| `event` | string | The event type, see [Events](#events). |
| `order` | object | The full order object. See the [Retrieve Order](retrieve-order.md) response for the complete schema. Each entry of `order.payments[]` carries its refund fields (`refund_status`, `refunded_amount_excl_tax`, `remaining_refundable_amount_excl_tax`…). |

## Events

| Event | When | How many times |
|-------|------|----------------|
| `order.updated` | Every time the order state is recomputed: a payment succeeds or fails, a refund, a subscription renewal or cancellation, a fulfillment change, a manual test from the order page... | Many per order. Read `order.intent_status` and `order.payments[]` to tell what happened. |
| `order.paid` | A **checkout order** is paid for the first time: its first payment succeeds, its free trial starts, a free order is settled, or you [grant access](#granted-access) to a product for free. Upsell orders never fire it. | Once per order. |
| `order.upsell_paid` | An **upsell order** is paid for the first time. An upsell order names its original order in `order.source_order_uuid`: a one-click upsell accepted after a hosted checkout, or an [embedded one-click upsell](embed.md#embedded-one-click-upsell-beta) created with `source_order`. | Once per order. |

An upsell order inherits the `external_id` and `metadata` of its original order when it was not
given its own, so the tracking attached to the checkout follows the upsell.

`order.paid` and `order.upsell_paid` are sent once per order, when `order.first_paid_at` is set.
They are not sent again for the next installments or subscription renewals: follow those with
`order.updated` and `order.payments[]`.

A single payment usually recomputes the order several times within a few seconds (customer return,
gateway notifications, invoicing), and each recomputation sends an `order.updated`. Several
identical `order.updated` in a row are expected: handle them idempotently, keyed on `order.uuid`
and the state you read.
Treat `order.uuid` as the idempotency key anyway, as any delivery can be retried. Enabling one of
these events only affects orders paid from then on: orders already paid are not replayed.

Each entry of `order.payments[]` also carries its 3-D Secure outcome in `three_ds` (flow, raw
authentication status and liability shift), see [Retrieve Order](retrieve-order.md).

## Granted access

From a product page of the dashboard, **Grant access** gives the product to a customer without
charging them: a partner, a team member, a customer who paid elsewhere. Your integration receives
it like a sale, so whatever you automated on a purchase runs for a granted access too.

A granted access is an ordinary order at 0:

- `order.updated` then `order.paid` are sent, once, as for any order paid for the first time;
- `order.intent_status` is `succeeded`, `order.amount_incl_tax` is `0.00` and `order.payments[]` is
  empty: there is no payment, no invoice and no fee;
- `order.items[]` holds the product and the offer you picked, with `is_fulfillable` set to `true`;
- `order.mode` is always `one_off`, even when the offer is a subscription: the access never renews
  and never expires. `order.subscription_status` stays `null`;
- `order.access_granted_at` is set. It is `null` for a sale: read it to tell a granted access from
  a purchase, for instance to keep it out of your revenue.

When you **revoke** the access (from the product page or the order page), `order.updated` is sent
with `order.intent_status` set to `canceled`, `order.access_revoked_at` set and
`order.items[].is_fulfillable` back to `false`. Remove the access on your side when you receive it,
as you do for a refund.

[Product Access](product-access.md) counts a granted access like a purchase.

### Example payload

```json
{
  "event": "order.upsell_paid",
  "order": {
    "uuid": "...",
    "source_order_uuid": "ordr_xxx_XXXXXX",
    "intent_status": "succeeded",
    "subscription_status": null,
    "installment_status": null,
    "current_period_ends_at": null,
    "locale": "fr",
    "currency": "EUR",
    "is_tax_incl": true,
    "tax_rate": 20,
    "amount_excl_tax": 100.00,
    "amount_tax": 20.00,
    "amount_incl_tax": 120.00,
    "..."
  }
}
```

## Signature verification

If you configure a **webhook secret** in your account settings, each webhook request will include a `X-Signature-256` header containing an HMAC-SHA256 signature of the JSON payload.

To verify the signature on your server:

1. Read the raw JSON body of the incoming request.
2. Compute the HMAC-SHA256 hash of that body using your webhook secret as the key.
3. Compare the computed hash with the value of the `X-Signature-256` header.

### Example (PHP)

```php
$payload = file_get_contents('php://input');
$signature = hash_hmac('sha256', $payload, $webhookSecret);

if (!hash_equals($signature, $_SERVER['HTTP_X_SIGNATURE_256'] ?? '')) {
    http_response_code(403);
    exit('Invalid signature');
}
```

### Example (Node.js)

```js
const crypto = require('crypto');

const signature = crypto
  .createHmac('sha256', webhookSecret)
  .update(rawBody)
  .digest('hex');

const trusted = Buffer.from(signature, 'hex');
const received = Buffer.from(req.headers['x-signature-256'] ?? '', 'hex');

if (trusted.length !== received.length || !crypto.timingSafeEqual(trusted, received)) {
  return res.status(403).send('Invalid signature');
}
```

> **Important:** Always use a constant-time comparison function (like `hash_equals` in PHP or `crypto.timingSafeEqual` in Node.js) to prevent timing attacks.

## Delivery status

Each webhook delivery is logged and can be viewed in the **Delivery history** section of the Webhooks settings page.

| Status | Description |
|--------|-------------|
| `succeeded` | The webhook was delivered successfully (HTTP 2xx response). |
| `failed` | The webhook delivery failed (non-2xx response or network error). |

## Testing

You can trigger a test webhook from any order detail page in your dashboard.
