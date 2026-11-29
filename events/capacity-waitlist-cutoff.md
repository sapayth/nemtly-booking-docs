---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Capacity, Waitlist, and Cutoff

_What this covers: how capacity (Spots per slot / Maximum attendees), the waitlist, and the booking cutoff work, their defaults, and how they interact to control who can book and when._

These settings live on the **Booking** step of the event editor. Together they determine how many people can book, what happens when a session or event fills up, and how close to the start customers can still book.

## The three settings

| Setting | Where it applies | Default | What it does |
|---|---|---|---|
| **Spots per slot** (Group) / **Maximum attendees** (Event) | Group and Event | 20 for Group, unlimited for Event | How many people can book one session (Group) or the event (Event) before it shows as full. 0 means unlimited. One-on-One has no capacity field: each slot holds one person. |
| **Allow waitlist** | Group and Event | On | Lets customers join a waitlist once capacity is reached. It has no effect on One-on-One. |
| **Close bookings (hours ahead)** | All types | 2 for One-on-One, 24 for Group, 48 for Event | Bookings stop this many hours before the start. |

The defaults are filled in when you pick the event type, and you can change them.

## Capacity

- **One-on-One:** each slot takes one booking. Once a slot is booked it is unavailable to everyone else, which prevents double-booking automatically.
- **Group:** set **Spots per slot** to your session capacity (e.g., 20 mats in a yoga studio). Each session counts its own bookings, and the booking form shows how many spots are left.
- **Event:** set **Maximum attendees** to your venue capacity (e.g., 100 attendees).

<!-- screenshot: Spots per slot field on the Booking step -->

## Waitlist

When **Allow waitlist** is on:

1. A session (Group) or the event (Event) fills up.
2. Customers see that it is full: a Group session is marked **Full · Waitlist**, and a full Event shows the waitlist in place of the booking form.
3. Instead of being turned away, they enter their name and email to join the waitlist. They get an email confirming they are on it.
4. Waitlist entries appear under **Nemtly Booking → Bookings**; filter by **Waitlisted** to see them. They don't use up a spot.

Nobody is moved off the waitlist automatically. When a spot opens up (for example, a booking is cancelled), contact the next person and change their booking's status to **Confirmed**.

<!-- screenshot: Allow waitlist toggle on -->

## Close bookings (hours ahead)

This sets how close to the start a customer can still book. Once a session is inside the window, it disappears from the booking form, and a booking sent for it is rejected. Sessions that have already started are never offered, whatever this is set to.

Typical values:

| Event type | Common cutoff | Why |
|---|---|---|
| One-on-One | 2 hours before start | Gives you notice to prepare for the appointment. |
| Group | A few hours to a day before start | Lets you finalize attendance and materials. |
| Event | 48 hours before | Gives the organizer time to finalize catering, seating, or logistics. |

Set it to 0 to take bookings right up to the start.

## How they interact

- **Capacity reached + waitlist off:** the session or event shows as full and new customers can't book.
- **Capacity reached + waitlist on:** new customers can join the waitlist instead of booking.
- **Inside the cutoff:** no new bookings, whatever capacity remains.
- **One-on-One:** each slot holds one person and becomes unavailable the moment it is booked. There is no waitlist.

## Can I change capacity after bookings exist?

Yes. Raise it to accept more bookings. Lowering it below the current number of bookings doesn't cancel any of them, but no new bookings are taken until the count drops below the limit.

## Can I turn the waitlist off later?

Yes. Turn off **Allow waitlist** on the event's Booking step. Customers stop seeing the waitlist form, and people already on it stay in your Bookings list.

## Related

- [Availability and Time Slots](./availability-and-time-slots.md)
- [Create a Group Class](./create-group-class.md)
- [Create a Single Event](./create-single-event.md)
- [Event Types Explained](./event-types-explained.md)
