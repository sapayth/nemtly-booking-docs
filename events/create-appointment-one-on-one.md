---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Create a One-on-One Appointment

_What this covers: step-by-step instructions for creating a private appointment where one customer books one time slot (for example, a consultation, tutoring session, or coaching call)._

A One-on-One event gives each customer your full attention for a fixed duration. Nemtly generates individual time slots from your weekly hours, and once a slot is booked it becomes unavailable to everyone else.

## Before you start

Set your default working hours at **Nemtly Booking → Settings → Business Hours**. A new appointment starts with these hours, and you can change them per event.

<!-- screenshot: Business Hours tab in Settings -->

## Step 1 — Open the event form

Go to **Nemtly Booking → Events → Add New**. The editor has six steps: **Basic Info**, **Schedule**, **Booking**, **Staff**, **Styling**, and **Review**.

## Step 2 — Basic Info

Enter the details customers see first.

| Field | Required | What to enter |
|---|---|---|
| Event Name | Yes | A clear name, e.g. "30-Minute Strategy Consultation". |
| Description | No | Rich text describing what the appointment covers. Shown on the booking page. |
| Timezone | Yes | Taken from your WordPress settings. The hours below are in this timezone. |
| Categories, Tags | No | Pick existing ones or create new ones inline. |

<!-- screenshot: Basic Info step for a consultation -->

## Step 3 — Schedule

This is where you choose the type and set up slots.

1. Under **Event type**, select **One-on-One**. Nemtly fills in One-on-One defaults: 30-minute slots, a 15-minute cooldown after each appointment, and bookings close 2 hours ahead.
2. Set **Slot duration**, how long each appointment lasts (15, 30, 45, 60, 90 or 120 minutes).
3. Set **Available hours**, the days and times Nemtly generates slots for (e.g., Monday–Friday, 9:00 AM – 5:00 PM). Turn days off, or add a second time block to keep a break free. See [Availability and Time Slots](./availability-and-time-slots.md).
4. Under **Location**, choose **Venue**, **Virtual**, or **Hybrid**, then enter the address, the meeting URL, or both.

Each slot holds one booking. There is no capacity field for One-on-One.

<!-- screenshot: Schedule step with One-on-One selected and slot duration set -->

## Step 4 — Booking

| Field | What it does |
|---|---|
| Price | Enter an amount for paid appointments, or 0 for free. Free events skip the payment step entirely. |
| Close bookings (hours ahead) | Slots stop taking bookings this many hours before they start. A common value is 2 hours. |
| Prep time before (minutes) | Time blocked off before each appointment. |
| Cooldown after (minutes) | Time blocked off after each appointment, e.g. 10 minutes between clients. |
| Booking form questions | Use the site-wide questions, or turn on **Use different questions for this event** to ask your own. |

This step also shows **Allow waitlist**, but it has no effect on One-on-One: a booked slot is simply taken.

<!-- screenshot: Booking step for a consultation -->

## Step 5 — Staff and Styling (optional)

- **Staff:** assign the people who take these appointments, each with an optional price and duration of their own. Customers can pick a person or **Any available**, and a time stays open until everyone assigned is booked. Leave it empty for a single shared calendar.
- **Styling:** pick a template, set colours, and upload a **Banner** image. The live preview shows the booking page as customers will see it.

## Step 6 — Review and publish

**Review** summarises every setting. Click **Publish** to make the appointment bookable, or **Save as Draft** to finish later. Only published events are bookable.

## How customers see it

Customers pick a date, then an available slot, and book it. That slot then disappears for everyone else, so double-booking is impossible. Display the booking form on any page with:

`[nemtly_booking_form event_id="123"]`

Replace `123` with your event's ID.

## Can I clone an appointment?

Yes. In **Nemtly Booking → Events**, use the **Duplicate event** action to copy an appointment's settings into a new one.

## Related

- [Event Types Explained](./event-types-explained.md)
- [Availability and Time Slots](./availability-and-time-slots.md)
- [Pricing: Free and Paid Events](./pricing-free-and-paid-events.md)
- [Capacity, Waitlist, and Cutoff](./capacity-waitlist-cutoff.md)
