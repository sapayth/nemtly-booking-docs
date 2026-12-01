---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.1
---

# Attendee Self-Rescheduling

Attendees can move their own bookings to another date or time from the customer dashboard, without contacting you.

## How it works for attendees

1. The attendee signs in to the dashboard page with a magic link sent to their email.
2. Each booking that can still be moved shows a **Reschedule** button.
3. Clicking it opens the same date calendar and time-slot picker used on the booking form, showing only what is open right now.
4. They pick a new date and time and click **Confirm new time**. The page reloads and the booking shows the new time.
5. The attendee and you both get an email with the old and new time.

<!-- screenshot: dashboard booking list with the Reschedule button and the date picker open -->

It is the same booking: the reference number, status and any payment stay as they were, and nobody is charged again. The old time becomes bookable by others immediately. If the booking was synced to Google Calendar, the calendar entry moves to the new time.

The button is hidden when:

- rescheduling is turned off,
- the booking is cancelled (only pending and confirmed bookings can be moved),
- the booking has already been rescheduled the maximum number of times,
- the booking starts within the reschedule deadline (or has already started), or
- the event is a one-off, single-date event (only appointment/slot-based and recurring events can be moved).

An attendee can only move bookings made with the email address they signed in with. The new time is always checked against live availability when they confirm, so a time that was just taken is refused with a message and they can pick another.

Rescheduling never changes the staff member, the event or the price.

## Settings

Go to **Nemtly Booking → Settings → Cancel & Reschedule**.

| Setting | Default | What it controls |
|---------|---------|------------------|
| Allow attendees to reschedule | Off | Whether attendees see the Reschedule button at all. |
| Deadline (hours) | 24 | How many hours before the booking's *current* start time rescheduling stops being available. |
| Maximum reschedules per booking | 1 | How many times one booking can be moved. The lowest allowed value is 1. |

These are global: they apply to every event.

## Emails

Two emails are sent when a booking is rescheduled: one to the attendee and one to the site admin email. Both show the previous and the new date and time.

## Not included

Changing the staff member, event or price while rescheduling, per-event overrides of these settings, and refunds or charge differences.
