# Affiliates

Manage the affiliates of your own program without opening the dashboard: add one, change their rate, pause them or end the partnership, and read what each of them sold.

| Endpoint | What it does | Token scope |
|----------|--------------|-------------|
| [`GET /api/v1/account/<account-uuid>/affiliates`](#list-affiliates) | Your affiliates, with their links and figures | Read only |
| [`GET /api/v1/affiliate/<affiliate-uuid>`](#retrieve-an-affiliate) | One affiliate | Read only |
| [`POST /api/v1/account/<account-uuid>/affiliates`](#add-an-affiliate) | Add an affiliate | Full access |
| [`PATCH /api/v1/affiliate/<affiliate-uuid>`](#update-an-affiliate) | Change their rate or status | Full access |
| [`DELETE /api/v1/affiliate/<affiliate-uuid>`](#end-a-partnership) | End the partnership | Full access |

The account UUID (`acct_...`) comes from [List Accounts](accounts.md). Only the account owner and the users who belong to the account team can call these endpoints. Any other token gets a `403`, including the affiliate's own.

These endpoints do exactly what the **Affiliation** pages of the dashboard do, with the same rules and the same figures.

## How affiliation works

- **An affiliate is another SquidLane account** that sells your products with their own link. They must already have a SquidLane account: nobody is invited by email.
- **Sales are attached on an Inflow Connect lane only**, through `?aff={code}` on the hosted link `/buy/{offer}`, or `aff` in [Create an Order](create-order.md).
- **An offer is open to affiliates once it has an affiliate commission.** An offer without one gives nothing to anyone, whatever the affiliate's rate.
- **The rate is a whole percentage, from 0 to 100, of the amount excluding tax.** An affiliate with their own `rate` earns it on every open offer; with `rate` at `null`, they earn each offer's own commission.
- **A rate is frozen on the order when it is created.** Changing a rate only affects the orders created afterwards.
- **SquidLane does not pay the commission.** You receive the whole sale and pay your affiliates yourself. These endpoints tell you what you owe.

## The affiliate object

Every endpoint below returns affiliates in this shape.

| Name | Type | Description |
|------|------|-------------|
| `uuid` | string | Identifier of the affiliate in your program (`aff_...`). Keep it: it is what the other endpoints expect. |
| `status` | string | `active`: their link attaches sales. `paused`: their link no longer attaches sales. `ended`: the partnership is over. In all three, what they already earned stays owed. |
| `code` | string | Their code, the value of `aff`. It never changes, even after a pause or a reactivation. |
| `rate` | int\|null | Their own rate, in percent. `null`: the commission of each offer. |
| `account.uuid` | string | Their SquidLane account. |
| `account.name` | string | Its display name. |
| **links[]** | | One link per offer open to affiliates. Empty while the affiliate is not `active`, or while no offer is open on an Inflow Connect lane. |
| `links[].offer_uuid` | string | |
| `links[].product_uuid` | string | |
| `links[].product_name` | string | |
| `links[].rate` | int | The rate they earn on this offer: their own, or the offer's. |
| `links[].url` | string | The link to hand to the affiliate. |
| **stats** | | What they sold, in one currency, over the dates asked for. Without dates: since the start. |
| `stats.currency` | string | Currency of the figures. Nothing is converted. |
| `stats.sales` | int | Payments that earned them a commission. |
| `stats.refunds` | int | Payments refunded or disputed, in full or in part. |
| `stats.volume` | string | Amount excluding tax of their sales, net of refunds. |
| `stats.commission` | string | What you owe them, net of refunds. |
| `stats.last_commission_at` | datetime\|null | Their last sale or refund. |
| `created_at` | datetime | |
| `updated_at` | datetime | |

A refund counts at the date of the refund, not of the sale: a November sale refunded in December leaves November unchanged and comes off December. A month you already paid never changes.

## List affiliates

```
GET /api/v1/account/<account-uuid>/affiliates
```

Every affiliate of your program, including those who sold nothing.

### Parameters

All parameters are optional. Unknown values are rejected with a `422`.

| Name | Type | Description |
|------|------|-------------|
| `status` | string | `active`, `paused` or `ended`. |
| `currency` | string | 3-letter currency of the figures. Defaults to the currency of most of your affiliate sales, or to your account currency while there is none. |
| `from` | date | Count only what happened from this date. |
| `to` | date | Count only what happened up to this date. A date without a time includes the whole day. |
| `sort` | string | `created` (default): most recently added first. `volume` or `commission`: highest first, over the dates asked for. |
| `page` | int | Page number. Defaults to `1`. |
| `per_page` | int | Affiliates per page. Defaults to `50`, capped at `200`. |

`from` and `to` narrow the figures, not the list: an affiliate without a sale over the period is still listed, at zero.

### Response

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| **affiliates[]** | | See [The affiliate object](#the-affiliate-object). |
| `currency` | string | Currency of the figures. |
| `currencies` | string[] | Every currency in which you owe commissions. Call once per currency to read them all. |
| `pagination.current_page` | int | |
| `pagination.per_page` | int | |
| `pagination.last_page` | int | |
| `pagination.total` | int | Total number of affiliates matching `status`. |

### Example

```
GET /api/v1/account/acct_m4x2_a1b2c3/affiliates?from=2026-12-01&to=2026-12-31
```

```json
{
    "affiliates": [
        {
            "uuid": "aff_fq1_Xk29Lm",
            "status": "active",
            "code": "k3v9x2ab",
            "rate": 40,
            "account": {
                "uuid": "acct_m5a1_d4e5f6",
                "name": "Jane Doe"
            },
            "links": [
                {
                    "offer_uuid": "offr_m4x2_g7h8i9",
                    "product_uuid": "prod_m4x2_a1b2c3",
                    "product_name": "Masterclass",
                    "rate": 40,
                    "url": "https://www.squidlane.com/buy/offr_m4x2_g7h8i9?aff=k3v9x2ab"
                }
            ],
            "stats": {
                "currency": "EUR",
                "sales": 12,
                "refunds": 1,
                "volume": "1150.00",
                "commission": "460.00",
                "last_commission_at": "2026-12-07T16:42:10+00:00"
            },
            "created_at": "2026-11-30T09:12:44+00:00",
            "updated_at": "2026-12-02T14:03:21+00:00"
        }
    ],
    "currency": "EUR",
    "currencies": ["EUR"],
    "pagination": {
        "current_page": 1,
        "per_page": 50,
        "last_page": 1,
        "total": 1
    },
    "success": true
}
```

## Retrieve an affiliate

```
GET /api/v1/affiliate/<affiliate-uuid>
```

Accepts `currency`, `from` and `to`, as above. Returns `affiliate`, in the shape of [The affiliate object](#the-affiliate-object).

## Add an affiliate

```
POST /api/v1/account/<account-uuid>/affiliates
```

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `email` | string | One of the two | Email of a user of the affiliate's SquidLane account. |
| `account_uuid` | string | One of the two | Or the affiliate's account ID (`acct_...`). Send one or the other, not both. |
| `rate` | int\|null | No | Their own rate, from `0` to `100`. Omitted or `null`: the commission of each offer. |

Returns a `201` with `affiliate`. The affiliate is `active` straight away and their links are in the response.

The affiliate is not notified by SquidLane, and does not have to accept: your program appears in their dashboard, under **Affiliation → My affiliate earnings**.

This endpoint is limited to 120 calls per minute. Beyond, it answers `429`: wait and retry.

### Errors

| Status | `error_code` | Meaning |
|--------|--------------|---------|
| `422` | `affiliate_account_not_found` | No SquidLane account matches this email or account ID. Ask the affiliate to create their SquidLane account first, then call again. |
| `409` | `already_affiliate` | This account is already in your program, whatever its status. The response carries the existing `affiliate`: use its `uuid` with [Update an Affiliate](#update-an-affiliate). Nothing was changed. |
| `422` | `self_affiliation` | An account cannot be its own affiliate. |
| `422` | | A missing or malformed field. See `errors`. |

### Example

```json
{
    "email": "jane@example.com",
    "rate": 40
}
```

Syncing a list you only know by email: call this endpoint for each email. A `201` adds the affiliate; a `409` hands you their `uuid`, to update their rate or status.

## Update an affiliate

```
PATCH /api/v1/affiliate/<affiliate-uuid>
```

| Name | Type | Description |
|------|------|-------------|
| `rate` | int\|null | Their own rate, from `0` to `100`. `null` goes back to the commission of each offer. |
| `status` | string | `active`, `paused` or `ended`. `active` reactivates a paused or ended affiliate, with the same code and links. |

Send one, the other, or both. An empty body is rejected with a `422` (`nothing_to_update`). Returns `affiliate`.

A new rate applies to the orders created from then on. Orders already created keep their rate, and what the affiliate already earned does not move. A subscription keeps, for all its renewals, the rate it had when it was created.

Sending the values the affiliate already has changes nothing and is safe to repeat.

## End a partnership

```
DELETE /api/v1/affiliate/<affiliate-uuid>
```

Sets the affiliate to `ended` and returns `affiliate`. Same as `PATCH` with `status: "ended"`.

Nothing is erased. The affiliate stays in your list, their link stops attaching sales, and what they earned so far stays owed and stays in your figures. To bring them back, [update](#update-an-affiliate) their status to `active`.
