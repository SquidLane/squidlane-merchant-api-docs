# List Payments

```
GET /api/v1/account/<account-uuid>/payments
```

Returns the payments received on the account, most recent first.

Only the account owner and the users who belong to the account team can call this endpoint. Any other token gets a `403`.

## Parameters

All parameters are optional. Unknown values are rejected with a `422`.

| Name | Type | Description |
|------|------|-------------|
| `status` | string | Filter on the payment status: `started`, `processing`, `succeeded`, `failed`, `canceled`, `refunded` or `chargeback`. All statuses are returned when omitted. `refunded` covers partial refunds too. |
| `mode` | string | Filter on the payment intent mode: `one_off` or `subscription`. |
| `currency` | string | Filter on the currency (ISO 4217, case insensitive). |
| `order_uuid` | string | Only the payments of that order. |
| `from` | date | Payments created at or after this date. |
| `to` | date | Payments created at or before this date. |
| `page` | int | Page number. Defaults to `1`. |
| `per_page` | int | Items per page. Defaults to `50`, capped at `200`. |

## Response

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| **payments[]** | | |
| `payments[].uuid` | string | Identifier of the payment. |
| `payments[].order_uuid` | string | Order the payment belongs to. |
| `payments[].order_external_id` | string|null | Custom identifier provided on the order. Never trust this data as it could be injected by the client in a checkout link. |
| `payments[].status` | string | `started`, `processing`, `succeeded`, `failed`, `canceled`, `refunded` or `chargeback`. A **partially** refunded payment also reads `refunded` — compare `remaining_refundable_amount_excl_tax` with `amount_excl_tax` to tell them apart. |
| `payments[].paid_at` | datetime|null | Moment the payment was captured. `null` until it succeeds. |
| `payments[].invoiced_at` | datetime|null | |
| `payments[].invoice_url` | string\|null | Link to the invoice of the payment, valid for 7 days, to show the customer on your own site. `null` when there is no invoice to show. See [Retrieve Order](retrieve-order.md). |
| `payments[].amount_excl_tax` | float | |
| `payments[].amount_tax` | float | |
| `payments[].amount_incl_tax` | float | Amount actually charged, tax included. |
| `payments[].currency` | string | ISO 4217 currency code. |
| `payments[].refund_status` | string\|null | `null` when the payment was never refunded, `pending` while the refunded amount is requested but the payment provider has not settled it yet, `confirmed` once the provider carries everything reported as refunded. |
| `payments[].refund_requested_at` | datetime\|null | Moment the first refund was requested on this payment. `null` when it was never refunded. |
| `payments[].refunded_amount_excl_tax` | float\|null | How much has been refunded so far, excluding tax, all refunds added up. |
| `payments[].refunded_amount_incl_tax` | float\|null | The same amount tax included — what the customer actually got back. |
| `payments[].remaining_refundable_amount_excl_tax` | float | What is still refundable, excluding tax. `0.00` once the payment is fully refunded. |
| `payments[].refund_fee_amount` | float\|null | Total refund fees charged on this payment. `null` when no fee applies. |
| `payments[].three_ds` | object\|null | The 3-D Secure outcome reported by the payment provider on the last charge attempt: `flow` (`frictionless`, `challenge`, `failed` or `none`), `authentication_status` (raw provider status) and `liability_shifted` (boolean). `null` when the provider reported none. |
| `payments[].lane.id` | int | |
| `payments[].lane.name` | string | |
| **payments[].recurrence** | | Describes whether this charge is part of a repeating series. |
| `payments[].recurrence.is_recurring` | boolean | `true` for a subscription charge or an installment charge. |
| `payments[].recurrence.type` | string | `one_off`, `subscription` or `installment`. |
| `payments[].recurrence.interval` | string|null | Billing interval of the subscription: `month`, `trimester`, `semester`, `year` or `biweekly` (every 2 weeks). `null` outside of a subscription. |
| `payments[].recurrence.installment_count` | int|null | Total number of installments. `null` outside of an installment plan. |
| `payments[].recurrence.sequence` | int | Rank of this charge in its series, starting at `1`. |
| `payments[].recurrence.is_first_payment` | boolean | `true` for the initial charge of the series. |
| `payments[].recurrence.subscription_status` | string|null | `active`, `canceling`, `past_due` or `expired`. |
| `payments[].recurrence.current_period_ends_at` | date|null | End of the current subscription period. |
| `payments[].created_at` | datetime | |
| `payments[].updated_at` | datetime | |
| **pagination** | | |
| `pagination.current_page` | int | |
| `pagination.per_page` | int | |
| `pagination.last_page` | int | |
| `pagination.total` | int | Total number of payments matching the filters. |

## Example

```json
{
  "payments": [
    {
      "uuid": "pay_m4x2_a1b2c3",
      "order_uuid": "ord_m4x2_z9y8x7",
      "order_external_id": null,
      "status": "succeeded",
      "paid_at": "2026-08-18T09:14:22+00:00",
      "invoiced_at": "2026-08-18T09:14:25+00:00",
      "invoice_url": "https://www.squidlane.com/invoice/pay_m4x2_a1b2c3?expires=...&signature=...",
      "amount_excl_tax": "41.66",
      "amount_tax": "8.33",
      "amount_incl_tax": "49.99",
      "currency": "EUR",
      "refund_status": null,
      "refund_requested_at": null,
      "refunded_amount_excl_tax": null,
      "refunded_amount_incl_tax": null,
      "remaining_refundable_amount_excl_tax": "41.66",
      "refund_fee_amount": null,
      "lane": { "id": 12, "name": "Bonzai (Acme)" },
      "recurrence": {
        "is_recurring": true,
        "type": "subscription",
        "interval": "month",
        "installment_count": null,
        "sequence": 3,
        "is_first_payment": false,
        "subscription_status": "active",
        "current_period_ends_at": "2026-09-18"
      },
      "created_at": "2026-08-18T09:14:20+00:00",
      "updated_at": "2026-08-18T09:14:25+00:00"
    }
  ],
  "pagination": {
    "current_page": 1,
    "per_page": 50,
    "last_page": 4,
    "total": 187
  },
  "success": true
}
```

## Errors

| Status | Description |
|--------|-------------|
| `403` | The authenticated user does not have access to this account. |
| `404` | Unknown account UUID. |
| `422` | Invalid filter value. |
