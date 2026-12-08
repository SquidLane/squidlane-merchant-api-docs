# Product Access

```
GET /api/v1/product/<product-uuid>/access
```

Tells who bought a product and whether each customer still has access to it.

- **Without `email`**: the paginated list of the customers who bought the product, most recent purchase first.
- **With `email`**: a yes/no answer for that single customer.

The product UUID (`prod_...`) is shown at the top of the product page of the dashboard and in its URL, and returned as `order.items[].product_uuid` by [Retrieve Order](retrieve-order.md).

Only the account owner and the users who belong to the account team can call this endpoint. Any other token gets a `403`.

## What "access" means

A customer has access as long as one of their orders of the product is being honored:

| Purchase | Has access |
|----------|------------|
| One-off payment | Once paid. Lost on a full refund or a chargeback. |
| Subscription | While `subscription_status` is `active` or `canceling` (canceled, but the paid period is still running), free trial included. Lost when it turns `past_due` or `expired`. |
| Installment plan | While `installment_status` is `active`, `completed` or `canceled`. Lost when it turns `defaulted` (an installment is left unpaid). |
| Access granted for free from the dashboard | As soon as you grant it. Lost when you revoke it. See [Granted access](webhooks.md#granted-access). |

This is the same flag as `order.items[].is_fulfillable` on [Retrieve Order](retrieve-order.md).

A customer is identified by the billing email of the order, compared case-insensitively. A customer who bought the product several times appears once, with every order listed, and has access as soon as one of them grants it.

A checkout that was opened but never paid is not a purchase: it is never listed.

## Parameters

All parameters are optional. Unknown values are rejected with a `422`.

| Name | Type | Description |
|------|------|-------------|
| `email` | string | Check a single customer instead of listing everyone. An empty or malformed email is rejected with a `422`. |
| `has_access` | boolean | List only the customers who currently have access (`true`) or who lost it (`false`). Ignored when `email` is given. |
| `page` | int | Page number. Defaults to `1`. Ignored when `email` is given. |
| `per_page` | int | Customers per page. Defaults to `50`, capped at `200`. Ignored when `email` is given. |

## Response — list of customers

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| `product.uuid` | string | |
| `product.name` | string | |
| **customers[]** | | One entry per customer email. |
| `customers[].email` | string | Billing email, lowercased. |
| `customers[].firstname` | string\|null | From the billing address of the most recent order. |
| `customers[].lastname` | string\|null | |
| `customers[].has_access` | boolean | `true` when at least one order below grants access. |
| **customers[].orders[]** | | The customer's orders of this product, most recent first. |
| `customers[].orders[].uuid` | string | Use it with [Retrieve Order](retrieve-order.md) for the full order. |
| `customers[].orders[].external_id` | string\|null | Custom identifier provided on the order. Never trust this data as it could be injected by the client in a checkout link. |
| `customers[].orders[].has_access` | boolean | Whether this order grants access. |
| `customers[].orders[].mode` | string | `one_off` or `subscription`. |
| `customers[].orders[].intent_status` | string | `started`, `processing`, `succeeded`, `failed`, `canceled` or `chargeback`. |
| `customers[].orders[].subscription_status` | string\|null | `active`, `canceling`, `past_due` or `expired`. `null` outside of a subscription. |
| `customers[].orders[].installment_status` | string\|null | `active`, `completed`, `canceled` or `defaulted`. `null` outside of an installment plan. |
| `customers[].orders[].current_period_ends_at` | date\|null | End of the current subscription period. |
| `customers[].orders[].first_paid_at` | datetime\|null | Moment the order first went through: first payment, or card saved at the start of a free trial. |
| `customers[].orders[].created_at` | datetime | |
| **pagination** | | |
| `pagination.current_page` | int | |
| `pagination.per_page` | int | |
| `pagination.last_page` | int | |
| `pagination.total` | int | Total number of customers matching the filters. |

### Example

```
GET /api/v1/product/prod_m4x2_a1b2c3/access?has_access=true
```

```json
{
  "product": { "uuid": "prod_m4x2_a1b2c3", "name": "Masterclass" },
  "customers": [
    {
      "email": "jane@example.com",
      "firstname": "Jane",
      "lastname": "Doe",
      "has_access": true,
      "orders": [
        {
          "uuid": "ordr_m5a1_z9y8x7",
          "external_id": null,
          "has_access": true,
          "mode": "subscription",
          "intent_status": "succeeded",
          "subscription_status": "active",
          "installment_status": null,
          "current_period_ends_at": "2027-01-15",
          "first_paid_at": "2026-12-15T09:14:22+00:00",
          "created_at": "2026-12-15T09:12:03+00:00"
        },
        {
          "uuid": "ordr_m3k7_q1w2e3",
          "external_id": null,
          "has_access": false,
          "mode": "subscription",
          "intent_status": "succeeded",
          "subscription_status": "expired",
          "installment_status": null,
          "current_period_ends_at": "2026-10-02",
          "first_paid_at": "2026-08-02T17:40:11+00:00",
          "created_at": "2026-08-02T17:38:54+00:00"
        }
      ]
    }
  ],
  "pagination": {
    "current_page": 1,
    "per_page": 50,
    "last_page": 1,
    "total": 1
  },
  "success": true
}
```

## Response — single customer (`email` given)

An email that never bought the product is a valid answer, not an error: the call returns a `200` with `has_purchased` and `has_access` set to `false`.

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| `product.uuid` | string | |
| `product.name` | string | |
| `email` | string | The email that was checked, lowercased. |
| `has_purchased` | boolean | `true` when this email bought the product at least once, even if the access was lost since. |
| `has_access` | boolean | `true` when this email currently has access to the product. |
| `customer` | object\|null | Same shape as an entry of `customers[]` above. `null` when the email never bought the product. |

### Example

```
GET /api/v1/product/prod_m4x2_a1b2c3/access?email=jane@example.com
```

```json
{
  "product": { "uuid": "prod_m4x2_a1b2c3", "name": "Masterclass" },
  "email": "jane@example.com",
  "has_purchased": true,
  "has_access": true,
  "customer": {
    "email": "jane@example.com",
    "firstname": "Jane",
    "lastname": "Doe",
    "has_access": true,
    "orders": [
      {
        "uuid": "ordr_m5a1_z9y8x7",
        "external_id": null,
        "has_access": true,
        "mode": "one_off",
        "intent_status": "succeeded",
        "subscription_status": null,
        "installment_status": null,
        "current_period_ends_at": null,
        "first_paid_at": "2026-12-15T09:14:22+00:00",
        "created_at": "2026-12-15T09:12:03+00:00"
      }
    ]
  },
  "success": true
}
```

```
GET /api/v1/product/prod_m4x2_a1b2c3/access?email=nobody@example.com
```

```json
{
  "product": { "uuid": "prod_m4x2_a1b2c3", "name": "Masterclass" },
  "email": "nobody@example.com",
  "has_purchased": false,
  "has_access": false,
  "customer": null,
  "success": true
}
```

## Errors

| Status | Description |
|--------|-------------|
| `403` | The authenticated user does not have access to the account of this product. |
| `404` | Unknown product UUID. |
| `422` | Invalid parameter, for instance an empty or malformed `email`. |
