---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Create a Group Class

_What this covers: step-by-step instructions for creating a class or workshop where several customers book the same time slot (for example, a yoga class, cooking workshop, or group coaching session)._

A Group event lets multiple attendees book into a single session. You set how many spots each session has, and the session stays open until it fills. The class repeats every week on the days and hours you choose. When a session is full, customers can join its waitlist.

## Before you start

Confirm your default working hours at **Nemtly Booking → Settings**. A new class starts with these hours, and you can change them per class.

<!-- screenshot: Settings availability defaults -->

## Step 1 — Open the event form

Go to **Nemtly Booking → Events → Add New**. The editor has six steps: **Basic Info**, **Schedule**, **Booking**, **Staff**, **Styling**, and **Review**.

## Step 2 — Basic Info

| Field | Required | What to enter |
|---|---|---|
| Event Name | Yes | E.g. "Beginner Vinyasa Yoga". |
| Description | No | Describe the class, what to bring, skill level, etc. |
| Timezone | Yes | Taken from your WordPress settings. The class times below are in this timezone. |
| Categories, Tags | No | Pick existing ones or create new ones inline. |

<!-- screenshot: Basic Info step for a yoga class -->

## Step 3 — Schedule

1. Under **Event type**, select **Group**. Nemtly fills in Group defaults: 60-minute sessions, 20 spots, bookings close 24 hours ahead, a 15-minute cooldown, and the waitlist on. You can change any of them.
2. Set **Slot duration**, the length of one session (e.g., 60 minutes).
3. Set **Available hours**, the days and times the class runs each week. Turn off the days it doesn't run, and set the hours on the days it does (e.g., Tuesday and Thursday, 6:00 PM – 7:00 PM). Nemtly splits each block into sessions of the slot duration, so a 6–7 PM block with 60-minute sessions gives one class each of those evenings.
4. Under **Location**, choose **Venue**, **Virtual**, or **Hybrid**, then enter the venue name, the meeting URL, or both.

<!-- screenshot: Schedule step with Group selected -->

## Step 4 — Booking

This step is where Group events differ most from One-on-One.

| Field | What it does |
|---|---|
| Price | The per-person cost. Set it to 0 for a free class; the payment step is skipped. |
| Spots per slot | Your class capacity: how many people can book one session before it shows as full. 0 means unlimited. |
| Close bookings (hours ahead) | Sessions stop taking bookings this many hours before they start. Sessions inside this window are no longer offered. |
| Prep time before (minutes) | Time blocked off before each session. |
| Cooldown after (minutes) | Time blocked off after each session, e.g. to reset the room. |
| Allow waitlist | Lets customers join the waitlist for a session that is full. |
| Booking form questions | Use the site-wide questions, or turn on **Use different questions for this event** to ask your own. |

For example, a yoga studio with 20 mats would set Spots per slot to 20.

<!-- screenshot: Booking step showing Spots per slot and Allow waitlist -->

## Step 5 — Staff and Styling (optional)

- **Staff:** assign the instructors who run the class. Leave it empty for a single shared calendar.
- **Styling:** pick a template, set colours, and upload a **Banner** image of the class or studio. The live preview shows the booking page as customers will see it.

## Step 6 — Review and publish

**Review** summarises every setting. Click **Publish** to make the class bookable. Only published events are bookable.

## How bookings fill up

Each session shows how many spots are left, for example "12 left". As customers book, that number goes down. When it reaches zero the session shows as **Full**.

If **Allow waitlist** is on, a full session reads **Full · Waitlist** and can still be picked. Choosing it shows a short form (name and email) instead of the booking steps, and the customer is added to that session's waitlist. Waitlist entries don't use up a spot.

## Can I run the same class on multiple days?

Yes. A Group class repeats every week on the days you set under **Available hours**. Add more days, or more time blocks on one day, to run it more often. There is no separate repeat setting and no end date. To run a different version of the class (another level or length), create a second Group event.

## Can customers see how many spots are left?

Yes. Each session in the booking form shows its remaining spots, and full sessions are marked **Full**.

## Related

- [Event Types Explained](./event-types-explained.md)
- [Availability and Time Slots](./availability-and-time-slots.md)
- [Capacity, Waitlist, and Cutoff](./capacity-waitlist-cutoff.md)
- [Pricing: Free and Paid Events](./pricing-free-and-paid-events.md)
