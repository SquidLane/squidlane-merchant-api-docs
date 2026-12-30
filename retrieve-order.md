# Retrieve Order

```
GET /api/v1/order/<order-uuid>
```

## Parameters

This endpoint does not require any parameters. The order to retrieve is determined by the order UUID in the URL.

## Response

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| `order` | object | |
| `order.uuid` | string | |
| `order.intent_status` | string | Status of the order intent. Can be `started`, `processing`, `succeeded`, `failed` or `canceled`. |
| `order.first_paid_at` | datetime\|null | Moment the order was paid for the first time (first successful payment, trial start or free settlement). `null` until then. Does not move afterwards. |
| `order.access_granted_at` | datetime\|null | Set when the order is an access you granted for free from the dashboard, instead of a sale. `null` for a sale. See [Granted access](webhooks.md#granted-access). |
| `order.access_revoked_at` | datetime\|null | Moment you revoked that granted access. `null` while it is active, and always `null` for a sale. |
| `order.subscription_status` | string | Status of the subscription. Can be `active`, `canceling`, `past_due` or `expired`. |
| `order.installment_status` | string | Status of the installment plan. Can be `active`, `defaulted`, `completed` or `canceled` (remaining installments dropped, see [Cancel a Subscription](cancel-subscription.md)). |
| `order.current_period_ends_at` | date | |
| `order.locale` | string | Locale of the order (ISO 639-1 language code). |
| `order.currency` | string | Currency of the order (ISO 4217 currency code). |
| `order.is_tax_incl` | boolean | |
| `order.tax_rate` | float | |
| `order.amount_excl_tax` | float | |
| `order.amount_tax` | float | |
| `order.amount_incl_tax` | float | |
| `order.first_amount_excl_tax` | float | |
| `order.first_amount_tax` | float | |
| `order.first_amount_incl_tax` | float | |
| `order.trial_days` | int | Free trial duration in days for the order. |
| `order.interval` | string | Interval of the order. Can be `month`, `trimester`, `semester`, `year` or `biweekly` (every 2 weeks). |
| `order.mode` | string | Mode of the order. Can be `one_off` or `subscription`. |
| `order.price_schedule` | array | Decreasing subscription price: the upcoming prices, from the next payment on, as ranges `{ from_payment, to_payment, amount_excl_tax, amount_tax, amount_incl_tax }` (`to_payment` is `null` on the last range: from then on). Empty when the price will not change anymore. See [Create Order](create-order.md#decreasing-subscription-price). |
| `order.external_id` | string | Custom identifier provided. This field is not unique and can be used for multiple orders. Never trust this data as it could be injected by the client in a checkout link. |
| `order.success_url` | string | URL to redirect the customer after a successful payment. |
| `order.cancel_url` | string | URL to redirect the customer after a canceled payment. |
| `order.metadata` | object | Custom metadata provided. Never trust this data as it could be injected by the client in a checkout link. |
| `order.billing_email_locked` | boolean | Indicates if the billing email is locked and cannot be changed by the customer. |
| `order.processSavedPaymentMethod` | string|null | Saved payment method processing status. Can be `pending`, `trying`, `failed`, or `null` when disabled. |
| `order.source_order_uuid` | string\|null | For an upsell order, the UUID of the original order it was offered after. `null` for a checkout order. See [Webhooks](webhooks.md#events). |
| `order.allowed_installment_count` | int | Allowed installment count for the order. (min:2, max:12) |
| `order.customer_order_url` | string | URL to access the customer's order management page. |
| **order.account** | | |
| `order.account.uuid` | string | |
| `order.account.name` | string | |
| `order.shippingAddress` | object | Shipping address. Only present if the order has a shipping address different from the billing address. Contains the same fields as `billingAddress`. |
| **order.billingAddress** | | |
| `order.billingAddress.type` | string | Billing address type (`personal` or `business`). |
| `order.billingAddress.firstname` | string | |
| `order.billingAddress.lastname` | string | |
| `order.billingAddress.email` | string | |
| `order.billingAddress.phone` | string | |
| `order.billingAddress.company_name` | string | |
| `order.billingAddress.line1` | string | |
| `order.billingAddress.line2` | string | |
| `order.billingAddress.postal_code` | string | |
| `order.billingAddress.city` | string | |
| `order.billingAddress.state` | string | |
| `order.billingAddress.country` | string | |
| `order.billingAddress.registration_number` | string | |
| `order.billingAddress.vat_number` | string | |
| **order.lane** | | |
| `order.lane.id` | int | |
| `order.lane.name` | string | |
| **order.items[]** | | |
| `order.items[].id` | int | |
| `order.items[].product_uuid` | string | |
| `order.items[].offer_uuid` | string | For an item added by an order bump, this is the uuid of the bump offer, not of the main offer. |
| `order.items[].bump_id` | int|null | Id of the order bump that added this item; `null` for a regular item. This id is displayed in the bump editor of your dashboard. |
| `order.items[].replaces_order_item_id` | int|null | For a `replace` bump, the id of the item this one replaced; otherwise `null`. |
| `order.items[].external_id` | string | Custom identifier provided for the order item (product variant for Shopify orders). |
| `order.items[].title` | string | |
| `order.items[].description` | string | |
| `order.items[].is_fulfillable` | boolean | |
| `order.items[].is_fulfilled` | boolean | |
| `order.items[].unit_amount` | float | Unit price. |
| `order.items[].amount` | float | Final line price after any promo code. |
| `order.items[].original_amount` | float|null | Original line price when a promo code is applied; otherwise `null`. |
| `order.items[].currency` | string | |
| `order.items[].is_tax_incl` | boolean | |
| `order.items[].unit_first_amount` | float | First unit price for a subscription. |
| `order.items[].first_amount` | float | Final first line price for a subscription, after any promo code. |
| `order.items[].original_first_amount` | float|null | Original first line price when a promo code is applied to a subscription; otherwise `null`. |
| `order.items[].coupon` | object|null | Immutable snapshot of the applied promo code, with `id`, `code`, and `percentage`. |
| `order.items[].trial_days` | int | Free trial duration in days for a subscription. |
| `order.items[].price_steps` | array|null | Decreasing subscription price of the line: `[{ from_payment, amount }]`, unit prices sorted by payment. `unit_amount` follows them as the payments are collected. |
| `order.items[].interval` | string | Interval of the order. Can be `month`, `trimester`, `semester`, `year` or `biweekly` (every 2 weeks). |
| `order.items[].mode` | string | Mode of the order. Can be `one_off` or `subscription`. |
| `order.items[].allowed_installment_count` | int | Allowed installment count for the order. (min:2, max:12) |
| `order.items[].affiliate_commission` | int | Affiliate commission percentage for the order item (min:0, max:100). |
| **order.payments[]** | | |
| `order.payments[].uuid` | string | |
| `order.payments[].status` | string | `started`, `processing`, `succeeded`, `failed`, `canceled`, `refunded` or `chargeback`. A **partially** refunded payment also reads `refunded` — read `remaining_refundable_amount_excl_tax` to tell them apart. |
| `order.payments[].paid_at` | datetime | |
| `order.payments[].invoiced_at` | datetime | |
| `order.payments[].invoice_url` | string\|null | Link to the invoice of the payment (or its receipt on a Stripe lane), to show the customer on your own site. It opens without signing in and is valid for **7 days**: read the order again to get a fresh one rather than storing it. On an Inflow lane, the invoice is issued to the customer by Inflow and carries your merchant name. `null` while the payment is not invoiced, and on Whop lanes. |
| `order.payments[].amount_excl_tax` | float | |
| `order.payments[].amount_tax` | float | |
| `order.payments[].amount_incl_tax` | float | |
| `order.payments[].currency` | string | |
| `order.payments[].refund_status` | string\|null | `null` when the payment was never refunded, `pending` while the refunded amount is requested but the payment provider has not settled it yet, `confirmed` once the provider carries everything reported as refunded. |
| `order.payments[].refund_requested_at` | datetime\|null | Moment the first refund was requested on this payment. `null` when it was never refunded. |
| `order.payments[].refunded_amount_excl_tax` | float\|null | How much has been refunded so far, excluding tax, all refunds added up. `null` when it was never refunded. |
| `order.payments[].refunded_amount_incl_tax` | float\|null | The same amount tax included — what the customer gets back. |
| `order.payments[].remaining_refundable_amount_excl_tax` | float | What is still refundable, excluding tax. `0.00` once the payment is fully refunded. |
| `order.payments[].refund_fee_amount` | float\|null | Total refund fees charged on this payment. `null` when no fee applies. |
| `order.payments[].three_ds` | object\|null | The 3-D Secure outcome reported by the payment provider on the last charge attempt. `null` when the provider reported none (other payment methods, or a payment that never reached authentication). |
| `order.payments[].three_ds.flow` | string\|null | `frictionless`, `challenge`, `failed` or `none`. |
| `order.payments[].three_ds.authentication_status` | string\|null | The raw 3DS authentication status as returned by the provider. |
| `order.payments[].three_ds.liability_shifted` | boolean\|null | `true` when chargeback liability shifted to the issuing bank. |
| **Timestamps** | | |
| `order.created_at` | datetime | |
| `order.updated_at` | datetime | |
| `order.deleted_at` | datetime | Present if the order has been deleted. |
