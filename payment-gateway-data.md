# Payment Provider Data

```
GET /api/v1/payment/<payment-uuid>/gateway-data
```

Returns what the payment provider (Inflow Pay, Stripe or Whop) said about a payment: the
payment object as SquidLane last read it from the provider, the disputes opened on it, and
the webhooks the provider sent about it. Use it for reconciliation, chargeback evidence or
to debug a payment with the provider's own vocabulary.

Only the account owner and the users who belong to the account team can call this endpoint.
Any other token gets a `403`. A **Read only** token is enough.

The same file can be downloaded from the payment page in SquidLane ("Payment provider data",
"Download JSON").

## Finding the payment uuid

Payments are listed by [List Payments](payments.md); the `uuid` field (`pay_…`) is what goes
in the URL.

## Response

| Name | Type | Description |
|------|------|-------------|
| `success` | boolean | Indicates if the request was successful. |
| `payment_uuid` | string | Identifier of the payment in SquidLane. |
| `provider` | string\|null | `inflowpay`, `stripe` or `whop`. `null` when the payment went through no provider. |
| `provider_payment_id` | string\|null | Identifier of the payment at the provider (`pay_…` at Inflow, `pi_…` at Stripe). `null` when the provider never created one. |
| `provider_status` | string\|null | The provider's own status of the payment, as last read (for Inflow: `PAYMENT_SUCCESS`, `DISPUTE_OPENED`, `FULLY_REFUNDED`…). |
| `fetched_at` | datetime\|null | Moment SquidLane last read the payment from the provider. |
| `payment` | object\|null | The payment object exactly as the provider returned it on that read. Its shape is the provider's: for Inflow it carries the `timeline`, the `depositAttempts` with their 3-D Secure outcome, the amounts in cents and the customer details. A Stripe object is returned without its `client_secret`. |
| **disputes[]** | | The disputes the provider notified on this payment, oldest first. Inflow only. |
| `disputes[].id` | string | Identifier of the dispute at the provider (`disp_…`). |
| `disputes[].status` | string | `INQUIRY`, `INQUIRY_CLOSED`, `OPENED`, `EVIDENCE_SUBMITTED`, `UNDER_REVIEW`, `WON`, `LOST`, `ACCEPTED` or `PREVENTED`. |
| `disputes[].reason` | string\|null | The reason given by the card network, for instance `FRAUDULENT` or `PRODUCT_NOT_RECEIVED`. |
| `disputes[].card_network` | string\|null | `VISA`, `MASTERCARD`, `AMEX`… |
| `disputes[].prevention_method` | string\|null | `VERIFI_RDR` or `ETHOCA_ALERT` when the dispute was settled by a forced refund before it reached the bank. |
| `disputes[].is_inquiry` | boolean | `true` for a request for information that is not (yet) a chargeback. |
| `disputes[].evidence_due_at` | datetime\|null | Deadline to submit evidence. |
| `disputes[].resolved_at` | datetime\|null | |
| `disputes[].updated_at` | datetime | Last event received on this dispute. |
| `disputes[].data` | object | The dispute object as the provider sent it last. |
| **webhooks[]** | | The webhooks received from the provider about this payment, oldest first. |
| `webhooks[].received_at` | datetime | |
| `webhooks[].code` | string | What SquidLane made of it: `inflow.webhook` (a payment event), `inflow.dispute`, `inflow.fraud_flagged`, `inflow.event_fetched` (an event re-read from Inflow's own log rather than delivered), `stripe.webhook` or `whop.webhook`. |
| `webhooks[].payload` | object | The webhook body as received, in the provider's shape. |

## Example

```json
{
  "payment_uuid": "pay_m4x2_a1b2c3",
  "provider": "inflowpay",
  "provider_payment_id": "pay_01JBXYZ",
  "provider_status": "PAYMENT_SUCCESS",
  "fetched_at": "2026-10-30T10:02:11+00:00",
  "payment": {
    "id": "pay_01JBXYZ",
    "status": "PAYMENT_SUCCESS",
    "amount": 4167,
    "amountTaxesIncluded": 5000,
    "currency": "EUR",
    "timeline": [
      { "status": "INITIATION", "createdAt": "2026-10-30T10:01:40Z" },
      { "status": "PAYMENT_SUCCESS", "createdAt": "2026-10-30T10:02:05Z" }
    ],
    "depositAttempts": [
      { "status": "succeeded", "authOutcome": { "threeDsOutcome": "frictionless", "liabilityShifted": true } }
    ]
  },
  "disputes": [],
  "webhooks": [
    {
      "received_at": "2026-10-30T10:02:08+00:00",
      "code": "inflow.webhook",
      "payload": { "eventType": "payment.settled", "payload": { "id": "pay_01JBXYZ", "status": "PAYMENT_SUCCESS" } }
    }
  ],
  "success": true
}
```

## Errors

| Status | Description |
|--------|-------------|
| `403` | The authenticated user does not have access to the account of this payment. |
| `404` | Unknown payment UUID. |
