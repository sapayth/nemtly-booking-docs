---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.7.0
---

# Refunds and Failed Payments

_What this covers: how to issue refunds, how to confirm they appear in Nemtly, and what happens when a payment fails._

## Refund from Nemtly

Open the payment in **Nemtly Booking → Payments** and click **Refund**. Refund all of it, or type a smaller amount. The money goes back through Stripe, and the booking stays as it is.

Card payments can also be refunded automatically when a customer cancels. See the **Refund on cancellation** setting in [Attendee Self-Cancellation](../bookings/attendee-cancellation.md).

## Refund from the Stripe Dashboard

You can also refund in Stripe. Nemtly picks the refund up through the webhook. The flow is:

1. You refund the charge in **Stripe Dashboard → Payments**.
2. Stripe sends a refund event through the webhook.
3. The webhook updates the booking and payment record in Nemtly automatically.

Because the webhook drives the update, a working webhook endpoint is essential. If the webhook is misconfigured, the refund may not reflect in Nemtly even though it succeeded in Stripe.

<!-- screenshot: Stripe Dashboard → Payments showing the Refund action on a charge -->

## How to verify a refund in Nemtly

After issuing the refund in Stripe:

1. Wait a moment for the webhook to deliver the event.
2. Go to **Nemtly Booking → Bookings** (or **Nemtly Booking → Payments**).
3. Confirm the booking and payment records show the refunded status.

If the status does not update, verify your webhook is delivering events (see the troubleshooting link below).

<!-- screenshot: Nemtly Bookings list showing a refunded payment status badge -->

## What happens when a payment fails

If a customer's card is declined or the charge otherwise fails:

- The booking stays in a **pending / not-confirmed** state.
- The booking is **not** confirmed until payment succeeds.
- The customer can **retry** the payment.

This behavior is intentional. It prevents the common problem of a booking being marked confirmed before the payment actually clears.

## Telling pending apart from failed

| Payment status | What it means | What you should do |
|---|---|---|
| **Pending** | Payment has been initiated but not yet completed (e.g., waiting on the customer or the bank). | Usually no action — it resolves when payment succeeds or fails. |
| **Failed** | The charge was attempted and rejected (declined card, insufficient funds, etc.). | The customer should retry with a valid payment method. |
| **Succeeded** | Payment completed successfully. | Booking is confirmed; no action needed. |

A **pending** booking has no failed charge behind it; a **failed** booking had a charge attempt that was rejected. In both cases the booking is not confirmed until a payment succeeds.

## Can I refund or cancel from inside Nemtly?

The financial refund always happens in **Stripe**. Within Nemtly you can manage the booking (e.g., cancel it), but to return money to the customer you must use the Stripe Dashboard.

## Related

- [Webhooks and Test Mode](./stripe-webhooks-test-mode.md)
- [Connecting Stripe](./connect-stripe.md)
- [Offline and Manual Payments](./offline-manual-payments.md)
- [Booking Statuses Explained](../bookings/booking-statuses.md)
