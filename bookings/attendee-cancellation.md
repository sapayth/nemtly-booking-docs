---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.7.0
---

# Attendee Self-Cancellation

Attendees can cancel their own bookings from the customer dashboard, without contacting you.

## How it works for attendees

1. The attendee signs in to the dashboard page with a magic link sent to their email.
2. Each booking that can still be cancelled shows a **Cancel Booking** button.
3. Clicking it asks for confirmation. After they confirm, the page reloads and the booking shows as **Cancelled**.
4. The attendee gets the usual "booking cancelled" email, exactly as if you had cancelled it from wp-admin.

<!-- screenshot: dashboard booking list with the Cancel Booking button -->

The button is hidden when:

- the booking is already cancelled,
- cancellation is turned off, or
- the booking starts within the cancellation deadline (or has already started).

An attendee can only cancel bookings made with the email address they signed in with.

## Settings

Go to **Nemtly Booking → Settings → Cancel & Reschedule**.

| Setting | Default | What it controls |
|---------|---------|------------------|
| Allow attendees to cancel | Off | Whether attendees see the Cancel button at all. |
| Cancellation deadline (hours) | 24 hours | How many hours before the start time cancellation stops being available. |
| Refund on cancellation | Handle it myself | What happens to a card payment when an attendee cancels. **Handle it myself:** nothing is refunded; you're emailed the amount to refund. **Refund in full automatically:** the card payment is refunded through Stripe straight away (a non-refundable [deposit](../payments/deposits.md) is kept). **No refunds:** nothing is returned. Offline payments are never refunded automatically. |

These are global: they apply to every event.

## Not included

Cancellation reasons, per-event overrides, and a cancellation history log. To move a booking instead of cancelling it, see [Attendee Self-Rescheduling](attendee-rescheduling.md).
