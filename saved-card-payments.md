# One-Click Payment with a Saved Card

After a first card payment, you can charge a **second order on the same card** without the
customer typing it again: no card form, just a 3D Secure confirmation, then back to your page.

Typical uses: a post-purchase upsell, an add-on offered right after signup, a second product
sold from inside your own platform.

The feature is driven by one parameter set when the order is created:
[`processSavedPaymentMethod`](create-order.md).

> **This is not a server-to-server charge.** The customer must be present, in the same browser,
> shortly after the first payment. You cannot charge a saved card in the background, days later,
> from your backend. See [Conditions](#conditions).

---

## How it works

```
1. The customer pays a first order by card (hosted checkout or embed).
   The card is saved at the payment gateway.

2. On your own page, you present the second offer.

3. The customer accepts. You create a second order with
   processSavedPaymentMethod: true and redirect them to its checkout_access_url.

4. SquidLane recognizes the customer, charges the saved card and sends them
   straight to 3D Secure. No card form is shown.

5. Payment confirmed: the customer lands on the success_url of the second order,
   and the order.updated webhook is sent to your backend.
```

The billing address and email of the first order are copied onto the second one. You don't
need to send them again.

---

## Conditions

The saved card is charged only if **all** of these hold:

| Condition | Detail |
|-----------|--------|
| Same browser session | The customer comes back to SquidLane in the same browser, within the session opened by the first order. A session lasts **2 hours**. |
| Previous successful card payment | An order paid by card on **the same account**, in that session. A free trial that hasn't been charged yet doesn't count. |
| Saved card | Apple Pay, Google Pay and bank transfers don't save a card. |
| Same currency | The saved card must match the currency of the second order. |

If any condition is missing, **nothing is charged silently**: the customer sees the regular
SquidLane checkout with the card form and can pay normally. You keep the sale, you only lose
the one-click.

---

## Step 1 — The first payment

### Hosted checkout

Nothing to do. The customer's browser visited SquidLane to pay, so the session is open.

### Embedded checkout

With [`embed.js`](embed.md), the payment happens inside your page and the customer's browser
never visits SquidLane, so there is no session yet. Open it once, when the payment succeeds, by
sending the customer through the `checkout_access_url` of the first order:

```js
SquidLane.mount({
  embedUrl: order.embed_url,
  container: "#squidlane-checkout",
  onSuccess: () => {
    // Opens the SquidLane session, then redirects at once to the order's success_url.
    window.location.href = order.checkout_access_url;
  },
});
```

The customer sees nothing: the order is already paid, so SquidLane redirects immediately to
its `success_url`. Point that `success_url` at the page where you present the second offer.

---

## Step 2 — Create the second order

Create it when the customer accepts, not before — an order created in advance for a customer
who declines stays unpaid in your dashboard.

### Static offer, no backend

Link straight to the offer's payment link with the parameter:

```html
<a href="https://www.squidlane.com/buy/offr_sta_XXXXXX?processSavedPaymentMethod=1&success_url=https%3A%2F%2Fyourapp.com%2Fthank-you">
  Yes, add it for €49
</a>
```

### Flexible offer, via the API

```bash
curl -X POST https://www.squidlane.com/api/v1/orders \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "offer": "offr_fve_XXXXXX",
    "amount": 49.00,
    "currency": "EUR",
    "is_tax_incl": true,
    "mode": "one_off",
    "title": "Travel edition",
    "processSavedPaymentMethod": true,
    "success_url": "https://yourapp.com/thank-you",
    "cancel_url": "https://yourapp.com/thank-you"
  }'
```

Then redirect the customer to the returned `order.checkout_access_url`.

> Use `checkout_access_url`, not `embed_url`. The saved card is charged by the hosted checkout;
> mounting the embed on this order would show the regular card form.

---

## Step 3 — After the payment

The customer is redirected to the `success_url` of the second order: your thank-you page, or
another offer page if you want to chain a further one-click payment (the mechanism works again
as long as the session is alive).

| Moment | What the customer sees |
|--------|------------------------|
| Clicks your button | Your page, then an immediate redirect. |
| Card is charged | Their bank's 3D Secure page. |
| Back from the bank | A short waiting screen during confirmation. |
| Payment confirmed | Your `success_url`. |
| Payment declined | The regular SquidLane checkout, where they can pay with another card. |

---

## Tracking the order

[`GET /api/v1/order/{uuid}`](retrieve-order.md) exposes the processing status in
`processSavedPaymentMethod`:

| Value | Meaning |
|-------|---------|
| `pending` | The order is flagged; the saved card hasn't been tried yet. |
| `trying` | The attempt is in progress (charge started, 3D Secure pending). |
| `failed` | The attempt didn't go through; the customer was sent to the regular checkout. |
| `null` | Regular order, no saved-card processing. |

**Always fulfill from the signed [`order.updated` webhook](webhooks.md)**, never from the
browser redirect: a customer can close the tab during 3D Secure.

---

## Good to know

- **3D Secure is requested.** The customer confirms with their bank, but has no card to enter.
- **One attempt.** If the saved-card charge fails it isn't retried; the customer falls back to
  the regular checkout.
- **Installments.** There is no plan chooser in this flow. If the order sets
  [`allowed_installment_count`](create-order.md), the first installment is charged and the rest
  are scheduled with that count as the plan — say so on your button ("Yes, in 2 × €47").
  Without it, the full amount is charged at once.
- **Later payments.** Past the 2-hour session, or from another browser, the customer is no
  longer recognized and gets the regular card form. For charges that recur over time, use a
  [subscription](create-order.md) or installments instead.

---

See also: [Embedded Checkout](embed.md) · [Create an Order](create-order.md) ·
[Retrieve Order](retrieve-order.md) · [Webhooks](webhooks.md)
