# Free Trial in the Embedded Checkout

A subscription with a **free trial** works in the [embedded checkout](embed.md): the customer
enters their card on your own page, **nothing is charged**, the subscription starts in trial,
and the first charge only happens when the trial ends.

There is no extra option to pass to the script — the trial comes from the order, and the embed
adapts on its own.

---

## How it works

```
1. Your backend creates an order with a trial              ── POST /api/v1/orders
   (trial_days on a flexible offer, or a static offer          └─► order.embed_url
   already configured with a trial)

2. Your frontend mounts the embed with embed_url — exactly as usual.

3. The customer enters their card. It is saved (card setup) WITHOUT a charge.
   3D Secure is handled automatically.

4. A few seconds later, the gateway flips the subscription to trial.
   The order is won: intent_status = succeeded, subscription_status = active.

5. The order.updated webhook is sent to your backend → that is your fulfillment signal.

6. At the end of the trial, the first payment is charged automatically.
```

---

## Step 1 — Create the order

### Flexible offer

Add `trial_days` to the request body: between `1` and `365` days, only with
`mode: "subscription"`.

```bash
curl -X POST https://www.squidlane.com/api/v1/orders \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "offer": "offr_fve_XXXXXX",
    "amount": 29.00,
    "currency": "EUR",
    "is_tax_incl": true,
    "mode": "subscription",
    "interval": "month",
    "trial_days": 7,
    "email": "customer@example.com",
    "firstname": "Jean",
    "lastname": "Dupont",
    "success_url": "https://yourapp.com/success"
  }'
```

The response carries `order.embed_url` like any other order.

### Static offer

Nothing to pass: if the offer is configured with a trial in SquidLane, the order inherits it.

### The one rule

**An offer with a trial must be alone in the order.** No second item, no order bump.
Otherwise order creation answers:

```json
{
  "success": false,
  "error": "A subscription offer with a trial cannot be combined with other offers.",
  "error_code": "trial_offer_must_be_alone"
}
```

---

## Step 2 — Mount the checkout

Exactly the same code as for a regular payment:

```html
<div id="squidlane-checkout"></div>
<script src="https://www.squidlane.com/embed.js"></script>
<script>
  SquidLane.mount({
    embedUrl: embed_url,
    container: "#squidlane-checkout",
    locale: "en",
    buttonText: "Start my free trial",
    onSuccess: (result) => { window.location.href = "/thank-you"; },
    onError: (e) => alert(e.message),
  });
</script>
```

`buttonText` is recommended: the default label talks about paying, while here the customer
is not paying anything yet.

---

## What changes in `onSuccess`

Nothing was charged, so there is **no payment id**. What comes back is the saved card, in
`setup_id`:

```js
{
  status: "succeeded",
  confirmed: true,
  payment_id: null,          // null: no charge happened
  setup_id: "setup_XXXXXX",  // the card saved for the trial
  success_url: "https://yourapp.com/success",
  order: {
    uuid: "ordr_XXXXXX",
    mode: "subscription",
    interval: "month",
    trial_days: 7,
    amount: 29.0,            // the FIRST CHARGE, at the END of the trial — not an amount paid
    currency: "EUR",
    // ...
  }
}
```

> `order.amount` is the subscription price, not money collected. On a thank-you page, write
> "€29 / month starting <trial end date>" rather than "€29 paid".

`payment_id` and `setup_id` are mutually exclusive — test `result.setup_id` if you need to
tell the two cases apart in shared code.

### The confirmation delay

The gateway only flips the subscription to trial **a few seconds** after the card is saved.
The embed knows this: it polls the SquidLane server several times (up to ~15s) before calling
`onSuccess`.

If the server hasn't settled by then, `confirmed` is `false` and `onSuccess` still fires. It
is a UX signal, not a fulfillment signal.

**Always fulfill from the signed [`order.updated` webhook](webhooks.md)**, never from
`onSuccess` alone. A server-side follow-up catches the cases where the gateway is slow, so the
webhook always ends up being sent.

---

## What your backend sees

Once confirmed, [retrieving the order](retrieve-order.md) (`GET /api/v1/order/{uuid}`) or
reading the webhook payload:

| Field | Value during the trial |
|-------|------------------------|
| `intent_status` | `succeeded` — the order is won, even without a payment |
| `subscription_status` | `active` |
| `trial_days` | the trial length in days |
| `current_period_ends_at` | the **end of the trial** = order date + `trial_days` |
| `payments` | **empty** until the first charge |

In other words, a trialing order is a won order with no payment line. If your fulfillment
logic checks "there is a succeeded payment", switch it to `intent_status === "succeeded"`.

When the trial ends, the first payment lands, `current_period_ends_at` moves to the end of the
trial plus one interval, and another `order.updated` is sent.

---

## Cancelling during the trial

[`POST /api/v1/order/{uuid}/cancel-subscription`](cancel-subscription.md), like any other
subscription. `subscription_status` moves to `canceling` until `current_period_ends_at` (the
end of the trial), then `expired`. Nothing is ever charged.

---

## When the card setup fails

The SDK routes failures (declined card, failed 3DS) to `onError` with `code: "PAYMENT_FAILED"`.
The intent is canceled on the SquidLane side and the customer can retry: the embed opens a
fresh session on the same order, and the retry button is handled by the script.

---

## Current limits

| Case | Embed | Alternative |
|------|-------|-------------|
| Subscription with a free trial | supported | — |
| Subscription with an **entry fee** (`first_amount`) | not yet | redirect to `checkout_access_url` |
| Trial + order bump / several items | rejected by the API | a separate order |
| One-click payment on the saved card | not inside the embed | redirect to `checkout_access_url` — see [One-Click Payment with a Saved Card](saved-card-payments.md) |

Currencies: `EUR`, `USD`, `GBP`. The trial is only offered on payment gateways that support
it; if none is available for the order, the embed answers `status: "unavailable"`.

---

## Full example

**Backend (Node/Express)**

```js
app.post("/api/start-trial", async (req, res) => {
  const r = await fetch("https://www.squidlane.com/api/v1/orders", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.SQUIDLANE_API_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      offer: process.env.SQUIDLANE_OFFER_UUID,
      amount: 29.0,
      currency: "EUR",
      is_tax_incl: true,
      mode: "subscription",
      interval: "month",
      trial_days: 7,
      email: req.body.email,
      firstname: req.body.firstname,
      lastname: req.body.lastname,
      external_id: `trial-${req.body.userId}`,
      success_url: "https://yourapp.com/success",
    }),
  });
  const data = await r.json();
  res.json({ embed_url: data.order.embed_url });
});
```

**Frontend**

```html
<div id="squidlane-checkout"></div>
<script src="https://www.squidlane.com/embed.js"></script>
<script>
  async function startTrial(customer) {
    const res = await fetch("/api/start-trial", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(customer),
    });
    const { embed_url } = await res.json();

    SquidLane.mount({
      embedUrl: embed_url,
      container: "#squidlane-checkout",
      locale: "en",
      buttonText: "Start my free trial",
      onSuccess: () => (window.location.href = "/thank-you"),
      onError: (e) => console.error(e),
    });
  }
</script>
```

**Webhook (fulfillment)**

```js
app.post("/webhooks/squidlane", express.raw({ type: "*/*" }), (req, res) => {
  // 1. verify the X-Signature-256 header — see webhooks.md
  const { event, order } = JSON.parse(req.body);
  if (event === "order.updated" && order.intent_status === "succeeded") {
    // Trialing: trial_days is set and nothing has been charged yet.
    grantAccess(order.external_id, { until: order.current_period_ends_at });
  }
  res.sendStatus(200);
});
```

---

See also: [Embedded Checkout](embed.md) · [Create an Order](create-order.md) ·
[Retrieve Order](retrieve-order.md) · [Webhooks](webhooks.md)
