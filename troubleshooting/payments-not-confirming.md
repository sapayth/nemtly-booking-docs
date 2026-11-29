---
product: nemtly-booking
section: troubleshooting
audience: user
plugin_version: 2.6.0
---

# Payments Not Confirming

_What this covers: what to do when a customer paid but the booking is not confirmed, or a booking is confirmed but the payment looks missing._

<!-- screenshot: Nemtly Booking → Bookings screen showing a booking with a pending payment status -->

This is the most common payment-related support issue, and it almost always traces back to one component: the **Stripe webhook**. Understanding what the webhook does is the key to fixing it.

---

## Why this happens

When a customer pays, Nemtly is designed so that a booking does not get confirmed until Stripe confirms the payment succeeded. This confirmation arrives as a **webhook** — a behind-the-scenes message Stripe sends to your site after the transaction completes.

If that message never arrives, or arrives but cannot be verified, the booking stays in a pending state even though the customer's card was charged. So the symptom ("paid but not confirmed") usually means the webhook is misconfigured, not that Nemtly is broken.

---

## The fix checklist

Work through these steps in order.

<!-- screenshot: Stripe Dashboard webhook endpoints page showing the endpoint URL and signing secret fields -->

1. **Confirm your site is publicly reachable.** Webhooks cannot reach a localhost or a password-protected staging site. The fix only works on a live site with a public URL.

2. **Check the webhook endpoint in Stripe.** In your Stripe Dashboard, under Developers → Webhooks, confirm an endpoint is registered pointing to:

   `https://yoursite.com/wp-json/nemtly-booking/v1/payments/webhook`

   Replace `yoursite.com` with your actual domain. The path must match exactly.

3. **Copy the exact signing secret.** Stripe gives each webhook endpoint a signing secret. Copy it without trailing spaces and paste it into **Nemtly Booking → Settings → Payments**. A single wrong character here is enough to block every confirmation.

4. **Send a test webhook from Stripe.** Still in the Stripe Dashboard webhook endpoint view, use the "Send test webhook" action to fire a sample event. Then check **Nemtly Booking → Bookings** and **Nemtly Booking → Payments** to see whether the test arrived.

5. **Clear any caching.** A caching plugin or a server-level cache can interfere with webhook delivery. Exclude the webhook path from caching.

---

## Pending vs. failed payments

These two states mean different things and need different responses.

<!-- screenshot: Nemtly Booking → Payments screen showing a list of payments with mixed statuses -->

| Payment status | What it means | What to do |
|---|---|---|
| Pending | The customer started checkout but Stripe has not confirmed the outcome yet — often a webhook delivery problem | Run the checklist above. If the charge succeeded in Stripe, the webhook is the missing link. |
| Failed | Stripe reported the payment did not succeed — a card decline, insufficient funds, or similar | No booking should confirm for a failed payment. The customer needs to retry with a valid payment method. |

You can verify any payment directly in your Stripe Dashboard by searching for the charge, then cross-reference the status shown in **Nemtly Booking → Payments**.

---

## How to manually verify a booking and payment

When a customer reports they paid but see no confirmation:

1. Open **Nemtly Booking → Bookings** and find the customer's booking by name or email.
2. Note the booking status and the linked payment status.
3. Open your Stripe Dashboard and search for the same customer or amount.
4. Compare the Stripe charge status with the Nemtly payment status.

If Stripe shows the charge succeeded but Nemtly shows pending, the webhook did not deliver — return to the checklist. If both show succeeded but the booking is still pending, re-saving the webhook secret in **Nemtly Booking → Settings → Payments** and sending a test webhook usually resolves it.

---

## How to refund

If a customer was charged in error or you need to reverse a transaction:

- Process the refund from your **Stripe Dashboard**. Locate the charge and use Stripe's refund action.
- After the refund is issued in Stripe, confirm the updated status appears in **Nemtly Booking → Payments**.

Nemtly reads payment outcomes from Stripe; the refund itself originates in Stripe.

---

## Reassurance

Unlike some booking plugins that confirm a booking the moment a form is submitted, Nemtly waits for Stripe to confirm payment success before marking a booking confirmed. This means you will not accidentally give away a slot to someone whose card was declined. The trade-off is that a broken webhook is the single most common cause of "paid but not confirmed" — which is why the checklist above resolves the vast majority of cases.

---

## Related

- [common-issues.md](./common-issues.md)
- [../payments/stripe-webhooks-test-mode.md](../payments/stripe-webhooks-test-mode.md)
- [../payments/refunds-failed-payments.md](../payments/refunds-failed-payments.md)
