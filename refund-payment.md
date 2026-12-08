# Refund a Payment

```
POST /api/v1/payment/<payment-uuid>/refund
```

Refunds a payment to the customer's original payment method, in full or in part.

Requires a **Full access** token. See [Authentication](authentication.md).

## Finding the payment uuid

Payments are listed by [List Payments](payments.md). Filter on `order_uuid` to get the
payments of a single order; the `uuid` field (`pay_…`) is what goes in the URL.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `amount_excl_tax` | float | Optional. How much to refund, **excluding tax**. The customer receives this amount plus the tax that was charged on it. Omit it to refund everything that is still refundable. |
| `reason` | string | Optional. Why the payment is refunded, for your own records. Up to 500 characters. |

`amount_excl_tax` is tax-exclusive because that is the basis the payment provider refunds
on. On a payment of `100.00` excluding tax and `120.00` including 20% tax, sending
`amount_excl_tax: 30` returns **36.00** to the customer.

You can refund the same payment several times, as long as the amounts add up to no more than
what was charged. `remaining_refundable_amount_excl_tax` in the response tells you what is
still refundable.

## What happens

1. The refund is sent to the payment provider.
2. The order is read again from the payment provider. **The provider accepts the refund
   before it shows it**, so the payment usually still reads `succeeded` in this response —
   it flips to `refunded` a few seconds later, and SquidLane keeps reading it back until it
   does. Trust `refunded_amount_excl_tax` and `remaining_refundable_amount_excl_tax`, which
   are recorded the moment the provider accepts the refund; `refund_status` reads `pending`
   until the provider has settled that amount, then `confirmed`. Poll
   [Retrieve Order](retrieve-order.md) or wait for your webhook if you need the final status:
   both carry the same refund fields on each entry of `order.payments[]`.
   A **partial** refund leaves the order standing: it stays paid and fulfilled, and the
   customer keeps what they did not get back. Only a full refund takes the order down.
3. The payment's revenue split is recomputed. What was refunded stops being credited to your
   balance; on a partial refund you keep the part the customer did not get back. When the
   sale is shared with an affiliate, the refund is shared too: each of you bears it in
   proportion to your share, and keeps the rest.
4. **Refund fee:** on a lane paid out through Bonzai, a fee is charged on your Bonzai
   balance for each refund: **2.9% of the refunded amount, tax included, plus 0.25** in EUR
   and GBP, **3.2% plus 0.25** in USD. It follows what you actually refund, so a partial
   refund costs proportionally less — but the fixed part is charged on **every** refund, so
   several small refunds on one payment cost more than a single larger one. It shows up in
   your ledger shortly after the refund.

## Response

`200` returns the refunded payment and the full order in the same shape as
[Retrieve Order](retrieve-order.md):

```json
{
  "success": true,
  "payment": {
    "uuid": "pay_t2x9d_Ab3kP0",
    "status": "refunded",
    "amount_excl_tax": "100.00",
    "amount_tax": "20.00",
    "amount_incl_tax": "120.00",
    "currency": "EUR",
    "refund_status": "confirmed",
    "refund_requested_at": "2026-09-19T10:42:00+00:00",
    "refunded_amount_excl_tax": "30.00",
    "refunded_amount_incl_tax": "36.00",
    "remaining_refundable_amount_excl_tax": "70.00",
    "refund_fee_amount": "1.29"
  },
  "order": { "...": "see Retrieve Order" }
}
```

`refund_fee_amount` is what this payment has been charged in refund fees **in total**, all
refunds added up, and `null` when no refund fee applies. Once the provider has confirmed,
a partially refunded payment reports the status `refunded` — read
`remaining_refundable_amount_excl_tax` to tell a partial refund from a full one, and
`refund_status` to tell a refund that is only requested (`pending`) from one the provider
has settled (`confirmed`).

Card refunds usually take 5 to 10 business days to reach the customer's statement.

## Errors

| Status | `error_code` | Meaning |
|--------|--------------|---------|
| `422` | `invalid_refund_amount` | `amount_excl_tax` is not a number, or is zero or negative. |
| `422` | `refund_amount_above_remaining` | More than what is still refundable. |
| `422` | `refund_already_running` | Another refund on this payment is being processed right now. |
| `422` | `payment_fully_refunded` | Everything charged has already been refunded. |
| `422` | `payment_not_refundable` | The payment did not succeed (pending, failed, cancelled, or disputed). |
| `422` | `gateway_refund_unsupported` | The payment provider on this payment does not support refunds. |
| `422` | `gateway_payment_missing` | No provider-side payment is attached to this payment. |
| `502` | `gateway_refund_failed` | The payment provider refused the refund. `message` carries its reason. **Nothing was refunded** — retrying is safe. |
| `502` | `gateway_unreachable` | The payment provider could not be reached, and we checked that no refund was registered. **Nothing was refunded** — retrying is safe. |
| `502` | `refund_outcome_unknown` | The payment provider could not be reached and we could not check whether the refund went through. **Do not retry blindly** — read the payment back first, the amount is held as refunded until we know. |
| `403` | — | The token is read-only, or the payment belongs to another account. |
| `404` | — | No payment with this uuid. |

## Example

Full refund:

```bash
curl -X POST https://www.squidlane.com/api/v1/payment/pay_t2x9d_Ab3kP0/refund \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"reason": "Customer changed their mind"}'
```

Partial refund of 30.00 excluding tax:

```bash
curl -X POST https://www.squidlane.com/api/v1/payment/pay_t2x9d_Ab3kP0/refund \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"amount_excl_tax": 30, "reason": "Shipping never arrived"}'
```

## Notes

- **Refunding does not cancel a subscription or an installment plan.** To stop future
  renewals, or the remaining installments after refunding one, call
  [Cancel a Subscription](cancel-subscription.md) as well.
- **The dashboard does the same.** The **Refund payment** button on a payment page runs the
  exact same refund, fee included, and lets you lower the amount for a partial refund.
- **Refunds made in the payment provider's own dashboard** are picked up the next time
  SquidLane reads the payment, and carry no refund fee.
- **Your webhook fires.** If the account has a webhook URL, an order update is sent once the
  order has been read again after the refund. See [Webhooks](webhooks.md).
