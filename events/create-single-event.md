---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Create a Single Event

_What this covers: step-by-step instructions for creating a one-off gathering with a fixed date and time, where attendees register for the event rather than picking a time slot (for example, a conference, meetup, webinar, or party)._

The Event type is designed for single gatherings. Unlike One-on-One and Group events, there are no time slots: customers simply register. You set a capacity, and you can offer a waitlist when the event fills up.

## Step 1 — Open the event form

Go to **Nemtly Booking → Events → Add New**. The editor has six steps: **Basic Info**, **Schedule**, **Booking**, **Staff**, **Styling**, and **Review**.

## Step 2 — Basic Info

| Field | Required | What to enter |
|---|---|---|
| Event Name | Yes | E.g. "Annual Marketing Meetup 2026". |
| Description | No | The agenda, speakers, what to expect, dress code, etc. |
| Timezone | Yes | Taken from your WordPress settings. The date and times below are in this timezone. |
| Categories, Tags | No | Pick existing ones or create new ones inline. |

<!-- screenshot: Basic Info step for a conference -->

## Step 3 — Schedule

1. Under **Event type**, select **Event**. Nemtly fills in Event defaults: unlimited attendees, bookings close 48 hours ahead, and the waitlist on.
2. Under **Date & time**, set the **Start & end date** (the same day for a one-day event) and the **Start time** and **End time**.
3. Under **Location**, choose **Venue**, **Virtual**, or **Hybrid**, then enter the venue name, the meeting URL, or both.

There is no slot setup for the Event type, because attendees register for the event itself, not a block of time within it.

<!-- screenshot: Schedule step with Event type and the date range picker -->

## Step 4 — Booking

| Field | What it does |
|---|---|
| Price | The ticket price. Set it to 0 for a free event; the payment step is skipped. |
| Maximum attendees | Your venue or capacity limit: how many people can register. 0 means unlimited. |
| Close bookings (hours ahead) | Registration closes this many hours before the start. For events, a longer cutoff is common (e.g., 48 hours). |
| Allow waitlist | Lets people join a waitlist once the event reaches capacity. |
| Booking form questions | Use the site-wide questions, or turn on **Use different questions for this event** to ask your own. |

For example, a meetup capped at 100 attendees would set Maximum attendees to 100 and Close bookings to 48 hours.

<!-- screenshot: Booking step for an Event with capacity set -->

## Step 5 — Staff and Styling (optional)

- **Staff:** assign the people who run the event. Leave it empty if nobody needs assigning.
- **Styling:** pick a template, set colours, and upload a **Banner** image (a logo, venue photo, or speaker collage). The live preview shows the booking page as customers will see it.

## Step 6 — Review and publish

**Review** summarises every setting. Click **Publish** to open registration, or **Save as Draft** to finish later. Only published events are bookable.

## How customers register

Customers visit your booking page, see the date, details and remaining spots, and register. Each registration counts toward **Maximum attendees**. When capacity is reached, registration closes, and with **Allow waitlist** on customers can join the waitlist instead. Registration also closes once the event is inside its **Close bookings** window.

Display the booking form on any page with:

`[nemtly_booking_form event_id="123"]`

Replace `123` with your event's ID.

## Can I run a recurring event?

Not with the Event type: each Event has one fixed date and time. For a gathering that happens again, duplicate it from **Nemtly Booking → Events** (the **Duplicate event** action) and change the date. For something that runs at the same time every week, use a [Group class](./create-group-class.md) instead.

## Can I change the date after publishing?

Yes. Edit the event at **Nemtly Booking → Events** and update the date. Customers who already registered booked the original date, so tell them about the change.

## Related

- [Event Types Explained](./event-types-explained.md)
- [Capacity, Waitlist, and Cutoff](./capacity-waitlist-cutoff.md)
- [Pricing: Free and Paid Events](./pricing-free-and-paid-events.md)
- [Categories and Tags](./categories-and-tags.md)
