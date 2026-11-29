---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.0
---

# Cancel & Edit Bookings

_What this covers: how to cancel, edit, or delete bookings, and how to act on many bookings at once._

The Actions column on the **Nemtly Booking → Bookings** screen gives you four controls for each booking: View, Edit, Cancel, and Delete. This guide explains each one and what happens behind the scenes.

<!-- screenshot: the Actions column showing View, Edit, Cancel, and Delete buttons -->

## Editing a booking

Click **Edit** on any booking to open the edit screen. From here you can:

- Change the booking **status** (for example, move a Pending booking to Confirmed).
- Update internal **notes** attached to the booking.
- Change the **slot**, where the event and its availability allow it.

Editing is useful when you need to correct a detail, leave a note for yourself, or manually move a customer to a different time.

<!-- screenshot: the Edit Booking screen with status, notes, and slot fields -->

## Cancelling a booking

Cancelling a booking marks it as cancelled without removing the record, so you keep a history of what happened. To cancel a booking:

1. Click **Cancel** in the Actions column.
2. Choose whether to notify the attendee by email.
3. Confirm the cancellation.

When you cancel a booking, the slot frees up immediately and becomes available for others to book. This happens server-side, so there is no risk of the slot being double-booked. The availability on your frontend updates right away.

<!-- screenshot: the cancel confirmation prompt with the notify-attendee option -->

## Deleting a booking

Delete permanently removes a booking from your system. Use this when you want no trace of the booking to remain. This action cannot be undone, so use it carefully. Cancelling is usually preferable to deleting when you want to preserve a record.

## Acting on many bookings at once (bulk actions)

When you need to update several bookings at the same time, use the bulk actions. Select the checkbox next to each booking you want to affect, then choose from:

| Bulk action | What it does |
|---|---|
| Change status | Move all selected bookings to a new status |
| Export to CSV | Download all selected bookings as a CSV file |
| Delete | Permanently remove all selected bookings |

Bulk actions save time when, for example, you need to confirm a batch of pending bookings at once or export a month's worth of bookings for your records.

<!-- screenshot: the table with several rows selected and the bulk actions menu open -->

## A note on availability

Because availability updates the moment a booking is cancelled, you can confidently rebook freed slots. The system prevents double-booking on its own, so you never have to worry about two customers ending up in the same slot.

See [Booking Statuses](booking-statuses.md) to understand the full lifecycle of a booking, and [Manage Bookings](manage-bookings.md) for an overview of the bookings screen.

## Related

- [Manage Bookings](manage-bookings.md)
- [Booking Statuses](booking-statuses.md)
- [Customer Dashboard & Magic Links](customer-dashboard-magic-links.md)
