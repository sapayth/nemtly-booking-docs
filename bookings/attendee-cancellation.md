---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.0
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

| Setting | Default | What it controls |
|---------|---------|------------------|
| `cancellation_allowed` | Off | Whether attendees see the Cancel button at all. |
| `cancellation_deadline` | 24 hours | How many hours before the start time cancellation stops being available. |

These are global: they apply to every event. There is no toggle on the Settings page, so cancellation stays off until `cancellation_allowed` is enabled through the settings API.

## Not included

Automatic refunds (cancelling does not touch payments), cancellation reasons, per-event overrides, and a cancellation history log. To move a booking instead of cancelling it, see [Attendee Self-Rescheduling](attendee-rescheduling.md).
