# SquidLane Merchant API

Welcome to the SquidLane Merchant API documentation.

**Base URL:**

```
https://www.squidlane.com/api/v1
```

## Token scopes

Personal access tokens are created from **Settings → API Tokens**, with one of two scopes:

| Scope | What it can do |
|-------|----------------|
| **Read only** | Every `GET` endpoint: accounts, balances, payments, orders, product access, affiliates. |
| **Full access** | The same, plus every endpoint that changes data: [Create an Order](create-order.md), [Update an Order Item](update-order-item.md), [Cancel a Subscription](cancel-subscription.md), [Refund a Payment](refund-payment.md), and adding, updating or ending [Affiliates](affiliates.md). |

Pick **Read only** for reporting and monitoring integrations. A read-only token calling a write endpoint gets a `403`.

Tokens created before scopes existed keep full access.

## Table of contents

- [Authentication](authentication.md)
- [Retrieve Order](retrieve-order.md) — `GET /api/v1/order/{uuid}`
- [Create an Order](create-order.md) — `POST /api/v1/orders`
- [Update an Order Item](update-order-item.md) — `PATCH /api/v1/order-item/{id}` — change a subscription price
- [Cancel a Subscription](cancel-subscription.md) — `POST /api/v1/order/{uuid}/cancel-subscription`
- [Refund a Payment](refund-payment.md) — `POST /api/v1/payment/{uuid}/refund`
- [List Accounts](accounts.md) — `GET /api/v1/accounts`
- [Account Balances](balances.md) — `GET /api/v1/account/{uuid}/balances`
- [List Payments](payments.md) — `GET /api/v1/account/{uuid}/payments`
- [Product Access](product-access.md) — `GET /api/v1/product/{uuid}/access` — who bought a product, and whether a customer still has access to it
- [Affiliates](affiliates.md) — `GET`, `POST /api/v1/account/{uuid}/affiliates`, `GET`, `PATCH`, `DELETE /api/v1/affiliate/{uuid}` — add your affiliates, set their rate, pause or end them, and read what each one sold
- [Payment Provider Data](payment-gateway-data.md) — `GET /api/v1/payment/{uuid}/gateway-data` — the raw payment object, disputes and webhooks from Inflow, Stripe or Whop
- [Embedded Checkout](embed.md) — render the card form inside your own app (no redirect)
- [Free Trial in the Embedded Checkout](embed-free-trial.md) — start a subscription with a free trial, card saved without a charge
- [One-Click Payment with a Saved Card](saved-card-payments.md) — charge a follow-up order on the card saved at the first payment
- [Webhooks](webhooks.md)
