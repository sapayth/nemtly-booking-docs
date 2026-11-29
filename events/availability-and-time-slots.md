---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Availability and Time Slots

_What this covers: how weekly hours work, the difference between your default business hours and an event's own hours, and how time slots are generated for One-on-One and Group events._

Time slots only apply to **One-on-One** and **Group** events. The **Event** type has a fixed date and time and doesn't use slots. This guide explains where availability comes from and how slots are built from it.

## Where availability is set

There are two layers:

1. **Default business hours:** set once at **Nemtly Booking → Settings → Business Hours**. Every new One-on-One or Group event starts with these hours.
2. **The event's own hours:** the **Available hours** on the event's Schedule step. These are what customers can actually book. Changing them affects only that event, and changing the defaults later doesn't change events you've already created.

To re-apply your defaults to an existing event, click **Use business hours** above the weekly editor on the Schedule step and confirm. The event's hours are replaced with a copy of your current business hours; nothing changes until you save the event. The button only appears for One-on-One and Group events.

<!-- screenshot: Business Hours tab in Nemtly Booking Settings -->

## Setting weekly hours

Both places use the same weekly editor:

- Each day is on or off. A day that's off shows **Day off** and offers no slots.
- Each day that's on has one or more time blocks with a start and end time.
- Use **Add time block** to split a day, for example 9:00–12:00 and 14:00–17:00 to keep a lunch break free. Remove a block with **Remove time block**.

Hours repeat every week. There is no end date.

## Event settings that shape the slots

These are set per event, not in Settings:

| Setting | Step | What it does |
|---|---|---|
| Slot duration | Schedule | The length of each appointment or session: 15, 30, 45, 60, 90 or 120 minutes. |
| Prep time before (minutes) | Booking | Time blocked off before each slot. |
| Cooldown after (minutes) | Booking | Time blocked off after each slot. |
| Close bookings (hours ahead) | Booking | Slots stop taking bookings this many hours before they start. |
| Timezone | Basic Info | The timezone the event's hours are in. It defaults to your WordPress timezone. |

## How slots are generated

For each time block, Nemtly lays out slots one after another, from the block's start, with each slot taking its prep time, its duration and its cooldown. A slot is only offered if it ends inside the block.

For example, a 9:00–12:00 block with 30-minute slots and a 15-minute cooldown gives slots at 9:00, 9:45, 10:30 and 11:15.

Slots are then removed when:

- they have already started, or are inside the event's **Close bookings** window;
- they are full: one booking for One-on-One, or **Spots per slot** for Group (a full Group slot can still offer its waitlist);
- on an event with staff, none of the assigned staff are working or free at that time.

## Can I set different hours on different days?

Yes. Each day has its own blocks, so Monday can run 9:00–17:00 while Friday runs 9:00–12:00. Add several blocks to one day for split shifts.

## Can I block a single date, like a holiday?

No. Hours are weekly, so a holiday that falls on a working day still shows slots. Instead, turn that day off for the week, or set the event to Draft while you're away.

## Can I control when bookings open?

No. The booking calendar offers up to 60 bookable days within the next 90 days, and any slot on them outside the **Close bookings** window can be booked. Only the close time is configurable.

## Can I change the timezone?

Yes, per event, under **Basic Info → Timezone**. The event's hours, and the slot times customers see, are in that timezone.

## Related

- [Create a One-on-One Appointment](./create-appointment-one-on-one.md)
- [Create a Group Class](./create-group-class.md)
- [Capacity, Waitlist, and Cutoff](./capacity-waitlist-cutoff.md)
- [Event Types Explained](./event-types-explained.md)
