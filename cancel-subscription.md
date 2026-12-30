# Cancel a Subscription

```
POST /api/v1/order/<order-uuid>/cancel-subscription
```

Cancels the subscription carried by an order. The customer keeps access until the end of the
period they already paid for, and is never charged again.

On an order paid in installments (`order.installment_status` is `active` or `defaulted`),
the same call drops the remaining installments instead: the customer keeps what they paid
for, and the installments still due are never charged.

Requires a **Full access** token. See [Authentication](authentication.md).

## Parameters

None. The order uuid in the URL is the one returned by [Create an Order](create-order.md).

## What happens

The subscription is cancelled at the payment provider, then the order is read again from it.
`order.subscription_status` moves to `canceling` until `order.current_period_ends_at`, then
to `expired`.

On an installment plan, the cancellation is immediate at the provider: an installment that
failed and was being retried is not retried again. `order.installment_status` moves to
`canceled` and `order.current_period_ends_at` is cleared. The items stay fulfillable: to take
access away as well, refund the payments with [Refund a Payment](refund-payment.md).

The provider can accept the cancellation before it reports it, so the order may still read
`active` in this response; it settles within seconds. A `200` means the cancellation was
accepted — re-read the order with [Retrieve Order](retrieve-order.md), or wait for your
webhook, if you need to see the new status.

Nothing is refunded. To refund the last payment as well, call
[Refund a Payment](refund-payment.md). Refunding an installment does not cancel the
remaining ones either: after refunding the first installment, call this endpoint to stop the
next ones.

## Response

`200` returns the full order in the same shape as [Retrieve Order](retrieve-order.md):

```json
{
  "success": true,
  "order": { "...": "see Retrieve Order" }
}
```

## Errors

| Status | `error_code` | Meaning |
|--------|--------------|---------|
| `422` | `subscription_not_cancelable` | The order has no subscription that is `active` or `past_due`, and no installment plan that is `active` or `defaulted` — it is a one-off purchase paid in full, already cancelled, completed, or never started. |
| `502` | `gateway_cancel_failed` | The payment provider refused the cancellation. `message` carries its reason. |
| `403` | — | The token is read-only, or the order belongs to another account. |
| `404` | — | No order with this uuid. |

## Example

```bash
curl -X POST https://www.squidlane.com/api/v1/order/<order-uuid>/cancel-subscription \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json"
```

## Notes

- **The dashboard does the same.** The **Cancel subscription** button on an order page runs
  the exact same cancellation; on an installment plan it reads **Cancel remaining
  installments**.
- **Customers cannot stop an installment plan themselves.** The customer portal only lets
  them cancel a subscription; stopping installments stays a merchant decision, through this
  endpoint or the dashboard.
- **Your webhook fires.** If the account has a webhook URL, an order update is sent once the
  order has been read again after the cancellation. See [Webhooks](webhooks.md).
