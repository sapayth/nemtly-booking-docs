---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Event Types Explained

_What this covers: the three kinds of events you can create with Nemtly Booking and how to choose the right one._

When you create an event at **Nemtly Booking → Events → Add New**, you pick one of three event types on the Schedule step. The type controls how customers book, how slots are generated, and how capacity works. Picking a type fills in sensible defaults for it, which you can change on the next steps.

<!-- screenshot: The event type selector on the Schedule step showing the three options -->

## The three event types

| Event Type | Best For | How Booking Works | Capacity | Common Examples |
|---|---|---|---|---|
| **One-on-One** | Private appointments | Nemtly generates individual time slots within the weekly hours you set (e.g., every 30 minutes). One attendee per slot. | 1 attendee per slot | Consultations, tutoring, therapy, coaching |
| **Group** | Classes and workshops | Multiple people book the same session, which repeats every week at the hours you set. | **Spots per slot**, per session | Yoga, cooking classes, group coaching, fitness |
| **Event** | Single gatherings | One fixed start and end date and time. Customers register; there's no slot to pick. | **Maximum attendees** for the whole event | Conferences, meetups, webinars, parties |

## How to choose

Use these questions to narrow it down:

- **Does one person get your full attention for a set time?** Choose One-on-One. Nemtly generates a grid of time slots (like 9:00, 9:30, 10:00) and each slot goes to exactly one customer.
- **Do several people attend the same session at the same time, every week?** Choose Group. Everyone books the same session until its spots fill up.
- **Is it a one-off gathering on a specific date and time?** Choose Event. Customers register for that occasion rather than picking a slot.

## How slots and capacity differ by type

- **One-on-One:** once a slot is booked, it disappears for everyone else. Double-booking is prevented automatically. Defaults: 30-minute slots, a 15-minute cooldown after each appointment, and bookings close 2 hours ahead. With several staff assigned, a time stays open until every one of them is booked.
- **Group:** a session stays bookable until its bookings reach **Spots per slot**. Then it shows as full and, with **Allow waitlist** on, offers the waitlist instead. Defaults: 60-minute sessions, 20 spots, a 15-minute cooldown, bookings close 24 hours ahead, waitlist on.
- **Event:** there are no time slots. **Maximum attendees** applies to the whole event, and a full event offers the waitlist when it's on. Defaults: unlimited attendees, bookings close 48 hours ahead, waitlist on.

## Can I change an event's type later?

Yes: edit the event at **Nemtly Booking → Events** and pick another type on the Schedule step. Switching an event that already has bookings isn't recommended, though, because it changes how availability and capacity are counted for those bookings. Editing doesn't re-apply the new type's defaults, so check the Booking step afterwards. For a different format, it's usually cleaner to create a new event.

## Can I mix types?

Each event has exactly one type. If you run both private consultations and group classes, create separate events for each.

## Related

- [Create a One-on-One Appointment](./create-appointment-one-on-one.md)
- [Create a Group Class](./create-group-class.md)
- [Create a Single Event](./create-single-event.md)
- [Availability and Time Slots](./availability-and-time-slots.md)
