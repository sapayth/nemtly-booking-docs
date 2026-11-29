---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.6.0
---

# Stripe Webhooks and Test Mode

_What this covers: registering the webhook endpoint so bookings and payments stay in sync, and using Stripe test mode to practice before going live._

## Part 1 — Setting up the webhook endpoint

### Why the webhook matters

When a customer pays, Stripe processes the charge **asynchronously**. The webhook is how Stripe tells your site the payment actually succeeded. Without a working webhook:

- A booking could look confirmed before the payment is truly complete.
- A successful payment might never mark the booking as paid.

The webhook keeps your **booking status** and **payment status** reliably in sync.

### Register the endpoint in Stripe

In your [Stripe Dashboard](https://dashboard.stripe.com/), go to **Developers → Webhooks**, then click **Add endpoint**. Enter this URL (replacing the domain with your own):

```
https://yoursite.com/wp-json/nemtly-booking/v1/payments/webhook
```

<!-- screenshot: Stripe Dashboard → Developers → Webhooks → Add endpoint with the Nemtly URL entered -->

### Copy the signing secret

Once the endpoint is created, open it and copy the **Signing secret** (it begins with `whsec_`). Paste it into **Nemtly Booking → Settings → Payments** in the **Webhook Signing Secret** field, then save.

<!-- screenshot: Stripe webhook endpoint detail showing the Signing secret value -->

### Verify it is working

From the same endpoint page in Stripe, use the **Send test webhook** button. If the secret matches, the delivery will show as successful.

## Part 2 — Using test mode

### Switch to test keys

During setup, use Stripe's **test keys** so no real money changes hands. In **Nemtly Booking → Settings → Payments**, enter:

- **Publishable Key** starting with `pk_test_`
- **Secret Key** starting with `sk_test_`
- **Webhook Signing Secret** from your **test mode** webhook endpoint

### Pay with a test card

Place a test booking and use Stripe's test card number to simulate a successful payment:

| Field | Value |
|---|---|
| Card number | `4242 4242 4242 4242` |
| Expiry | Any future date |
| CVC | Any three digits |
| ZIP | Any valid ZIP |

No real charge is made. The booking should move to **confirmed** once the test payment succeeds.

<!-- screenshot: Nemtly checkout showing the Stripe Payment Element in test mode -->

### Going-live checklist

Before you accept real payments, confirm all of the following:

| # | Requirement |
|---|---|
| 1 | Your site is on a **public URL** (not localhost or a staging domain behind a login). |
| 2 | You have replaced test keys with **live keys** (`pk_live_` / `sk_live_`). |
| 3 | A **webhook endpoint is registered for live mode** with its live signing secret pasted into Nemtly. |
| 4 | You complete one **real small transaction** end to end. |

## Troubleshooting webhook problems

If payments succeed in Stripe but bookings stay pending in Nemtly, check:

- The endpoint URL is publicly reachable (a local dev site will not work).
- The signing secret in Nemtly **exactly matches** the one in Stripe (live vs. test matters).
- Re-run **Send test webhook** from the Stripe Dashboard to confirm delivery.

## Related

- [Connecting Stripe](./connect-stripe.md)
- [Refunds and Failed Payments](./refunds-failed-payments.md)
- [Offline and Manual Payments](./offline-manual-payments.md)
