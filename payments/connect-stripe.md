---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.6.0
---

# Connecting Stripe to Nemtly Booking

_What this covers: enabling built-in Stripe payments, collecting your three Stripe credentials, and entering them so you can start accepting real bookings._

## Why Stripe is built in

Nemtly Booking ships with **built-in Stripe payments** — no paid add-on or separate plugin required. Once connected, your customers can pay using credit and debit cards, Apple Pay, Google Pay, and any other methods you have enabled in your Stripe account, all from a single unified checkout interface.

Free events (price set to 0) skip the payment step entirely, so you do not need to connect Stripe if you only run free events.

## Step 1: Open the payments settings

In your WordPress admin, go to **Nemtly Booking → Settings → Payments**.

<!-- screenshot: Settings → Payments screen showing the Stripe fields and offline option -->

## Step 2: Get your three Stripe credentials

Log in to your [Stripe Dashboard](https://dashboard.stripe.com/) and gather the three values below. You will paste them into Nemtly in the next step.

| Credential | Prefix | Where to find it |
|---|---|---|
| **Publishable Key** | `pk_live_` or `pk_test_` | Stripe Dashboard → Developers → API keys |
| **Secret Key** | `sk_live_` or `sk_test_` | Stripe Dashboard → Developers → API keys (click **Reveal test/live key**) |
| **Webhook Signing Secret** | `whsec_` | Stripe Dashboard → Developers → Webhooks (open your endpoint, then **Signing secret**) |

<!-- screenshot: Stripe Dashboard → Developers → API keys showing Publishable and Secret keys -->

## Step 3: Paste the keys into Nemtly

Back in **Nemtly Booking → Settings → Payments**, paste each value into its matching field:

1. Paste the **Publishable Key** into the Publishable Key field.
2. Paste the **Secret Key** into the Secret Key field.
3. Paste the **Webhook Signing Secret** into the Webhook Signing Secret field.

## Step 4: Save

Click **Save Changes**. Stripe is now connected.

If you used **test keys** (`pk_test_` / `sk_test_`), you can simulate payments right away with no real charges. When you are ready to accept real money, replace the test keys with **live keys** (`pk_live_` / `sk_live_`) and update the webhook signing secret for live mode.

<!-- screenshot: Nemtly Payments settings with all three fields filled and Save Changes button -->

## Do I need to connect Stripe for every event?

No. You only need Stripe connected if you have at least one paid event. Free events never show a payment step, so you can leave Stripe disconnected until you are ready to sell.

## Related

- [Webhooks and Test Mode](./stripe-webhooks-test-mode.md)
- [Offline and Manual Payments](./offline-manual-payments.md)
- [Refunds and Failed Payments](./refunds-failed-payments.md)
- [Booking Statuses Explained](../bookings/booking-statuses.md)
