# Create an Order

```
POST /api/v1/orders
```

Creates a new order and returns a `checkout_access_url` — a signed link (valid 7 days) to redirect your customer to the checkout page.

> **Checkout URL parameters for static offers**
>
> For static offers, you can append parameters to the checkout URL (available on the product page) to pre-fill information for your customers.
> These parameters are client-controlled and can be easily altered.
> **They must never be trusted as-is.**
> Always validate, sanitize, and enforce all critical values on your server before processing them.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offer` | string | **Yes** | UUID of the offer to purchase (e.g. `"offr_fve_FHfOP6"`). |
| `email` | string | No | Customer's email address. Pre-fills the email field at checkout. |
| `billing_email_locked` | boolean | No | If `true`, the customer cannot change the billing email. Requires `email` to be set. |
| `processSavedPaymentMethod` | boolean | No | If `true`, the hosted checkout first tries the saved payment method from a previous successful order in the same browser session and account. It falls back to the normal checkout if unavailable or declined. See [One-Click Payment with a Saved Card](saved-card-payments.md). |
| `savedPaymentMethodFallback` | string | No | Requires `processSavedPaymentMethod: true`. What happens when the saved payment method cannot be charged (none found, declined, or 3-D Secure failed): `checkout` (default) shows the hosted checkout; `cancel_url` sends the customer to the order `cancel_url` instead and cancels the order, so they never see a payment page. Use `cancel_url` for an order bump that must not interrupt the funnel. Requires a `cancel_url` on the order or the account. |
| `source_order` | string | No | **Beta, API only.** UUID of a paid order of the same account whose saved card should be charged, for an [embedded one-click upsell](embed.md#embedded-one-click-upsell-beta). Requires `processSavedPaymentMethod: true`. Ignored on static offer links. The order is then an upsell order: it fires `order.upsell_paid` instead of `order.paid` (see [Webhooks](webhooks.md#events)) and inherits the `external_id` and `metadata` of the source order unless given its own. |
| `external_id` | string | No | Custom identifier for this order. Not unique — can be reused across orders. Searchable in your order history. |
| `metadata` | object | No | Custom key-value metadata for this order. |
| `affiliate_bonzai_id` | integer | No | Bonzai ID of the affiliate to credit for this order. The commission applied is the offer's `affiliate_commission`. Only taken into account on a Bonzai lane, where the commission is paid on the affiliate's Bonzai balance; on any other lane (Inflow Connect, Whop, Stripe) it is ignored and the order is created without affiliate — use `aff` on an Inflow Connect lane. Must be sent in the request body — it cannot be appended to `checkout_access_url`, which is signed. |
| `aff` | string | No | Affiliate code of one of your affiliates (Affiliation page of your dashboard, or `code` in [Affiliates](affiliates.md)). Only taken into account on an Inflow Connect lane, for an active affiliate of yours; an unknown or paused code is ignored and the order is created without affiliate. The sale is then tracked in your Affiliation dashboard and in your affiliate's, with their commission: their own rate, or the offer's `affiliate_commission`, on the amount excluding tax. SquidLane does not pay this commission: you pay your affiliates yourself. Takes precedence over `affiliate_bonzai_id`. On the hosted link `/buy/{offer}`, append `?aff={code}`. |
| `bumps` | int[] | No | Ids of the order bumps to apply, as if the customer had ticked them on the checkout. Only active bumps attached to `offer` are accepted (`422` with `error_code: "bump_not_found"` otherwise). The bump id is displayed in the bump editor of your dashboard; the resulting item carries it in `items[].bump_id`. |
| `success_url` | string | No | URL to redirect the customer after a successful payment. |
| `cancel_url` | string | No | URL to redirect the customer after a canceled payment. |
| `type` | string | No | Billing address type (`personal` or `business`). |
| `firstname` | string | No | Billing address first name. |
| `lastname` | string | No | Billing address last name. |
| `company_name` | string | No | Billing address company name. |
| `phone` | string | No | Billing address phone number. |
| `line1` | string | No | Billing address line 1. |
| `line2` | string | No | Billing address line 2. |
| `postal_code` | string | No | Billing address postal code. |
| `city` | string | No | Billing address city. |
| `state` | string | No | Billing address state. |
| `country` | string | No | Billing address country (ISO 3166-2 alpha-2, e.g. `"FR"`). |
| `registration_number` | string | No | Billing address registration number (business). |
| `vat_number` | string | No | Billing address VAT number (business). |

For a static offer link, use for example:

```text
https://www.squidlane.com/buy/offr_sta_XXXXXX?email=customer%40example.com&processSavedPaymentMethod=true
```

## Additional parameters for flexible offers

For **flexible offers**, the following fields are required at the **top level** of the request body, alongside `offer`.

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `amount` | number | **Yes** | Amount of the order item. Min: `3`, max: `50000`. |
| `currency` | string | **Yes** | Currency of the order item. Accepted values: `EUR`, `USD`, `GBP`. |
| `is_tax_incl` | boolean | **Yes** | Whether the amount includes tax. |
| `mode` | string | **Yes** | `one_off` or `subscription`. |
| `interval` | string | **Yes if `mode` is `subscription`** | Billing interval. Accepted values: `month`, `trimester`, `semester`, `year`, `biweekly` (every 2 weeks). |
| `title` | string | No | Title of the order item. |
| `description` | string | No | Description of the order item. |
| `quantity` | integer | No | Quantity (default: `1`). |
| `first_amount` | number | No | First payment amount, if different from the recurring `amount`. Min: `3`, max: `50000`. |
| `trial_days` | integer | No | Free trial duration for a subscription. Min: `1`, max: `365`. A trial subscription must be the only item in the order. |
| `price_steps` | array | No | Decreasing subscription price: lower unit prices from a given payment on. See [Decreasing subscription price](#decreasing-subscription-price). `subscription` mode only. |
| `allowed_installment_count` | integer | No | Number of installments for `one_off` mode. Min: `2`, max: `12`. |

### Decreasing subscription price

`price_steps` lowers the recurring unit price from a given payment on. `amount` is the price
of the first payments, until the first step.

```json
"amount": 199,
"price_steps": [
  { "from_payment": 2, "amount": 99 },
  { "from_payment": 3, "amount": 50 },
  { "from_payment": 5, "amount": 29 },
  { "from_payment": 13, "amount": 19 }
]
```

With a monthly `interval`, this charges 199 on the first payment, 99 on the second (after one
month), 50 on the third and fourth, 29 from the fifth to the twelfth, and 19 from the
thirteenth (after one year) on.

- `from_payment`: the payment the price applies from, `2` or more (the first payment is
  `amount`, or `first_amount` when set).
- `amount`: unit price, tax-inclusive or not following `is_tax_incl`, like `amount`.
  Min: `3`, max: `50000`. Multiplied by `quantity`; a promo code applies to every step.
- Each step must be lower than the price before it. At most 12 steps, in any order.
- A payment counts once it is collected: a failed renewal does not move the customer to
  the next price, and the trial is not a payment.

The checkout shows the full price schedule to the customer. Retrieve Order returns what is
left of it in `order.price_schedule`.

Only payment providers that can change the price of a running subscription are offered for
such an order. Whop cannot.

## Response

| Name | Type | Always present | Description |
|------|------|----------------|-------------|
| `success` | boolean | **Yes** | `true` if the order was created. |
| `order` | object | No | Present if `success` is `true`. |
| `order.uuid` | string | No | UUID of the created order. |
| `order.checkout_access_url` | string | No | Signed URL to redirect your customer to checkout. Valid for 7 days. |
| `order.embed_url` | string | No | Signed URL for the [embedded checkout](embed.md) (render the card form inside your own app). Valid for 2 hours. |
| `error` | string | No | Error message if the request failed. |
| `error_code` | string | No | Machine-readable error code. |

## Examples

### Static offer

```bash
curl -X POST https://www.squidlane.com/api/v1/orders \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "offer": "offr_sta_XXXXXX",
    "email": "customer@example.com",
    "billing_email_locked": true,
    "processSavedPaymentMethod": true,
    "external_id": "my-order-123",
    "success_url": "https://yourapp.com/success",
    "cancel_url": "https://yourapp.com/cancel"
  }'
```

### Flexible offer — one-time payment

```bash
curl -X POST https://www.squidlane.com/api/v1/orders \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "offer": "offr_fve_XXXXXX",
    "amount": 99.00,
    "currency": "EUR",
    "is_tax_incl": true,
    "mode": "one_off",
    "email": "customer@example.com",
    "billing_email_locked": true,
    "processSavedPaymentMethod": true,
    "external_id": "my-order-123",
    "metadata": { "workspace_id": 1 },
    "success_url": "https://yourapp.com/success",
    "cancel_url": "https://yourapp.com/cancel"
  }'
```

### Flexible offer — subscription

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
    "email": "customer@example.com",
    "billing_email_locked": true,
    "external_id": "my-order-123",
    "metadata": { "workspace_id": 1 },
    "success_url": "https://yourapp.com/success",
    "cancel_url": "https://yourapp.com/cancel"
  }'
```

### Success response

```json
{
  "success": true,
  "order": {
    "uuid": "ord_XXXXXX",
    "checkout_access_url": "https://www.squidlane.com/checkout/...",
    "embed_url": "https://www.squidlane.com/api/v1/embed/ord_XXXXXX?expires=...&signature=..."
  }
}
```

### Error response

```json
{
  "success": false,
  "error": "Offer validation failed: The amount field is required.",
  "error_code": "offer_validation_failed"
}
```

A request refused for its content (validation, inactive lane or bump, incompatible offer...)
returns HTTP `422` with `success: false` and an `error_code`. Nothing is created: no order is
left behind, and the request can be fixed and sent again. A `5xx` means an unexpected failure
on our side, and no order is created either.
