---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.0
---

# Managing Bookings

_What this covers: how to view, search, filter, and export your bookings from the admin screen._

## Where to find your bookings

All bookings made on your site are collected in one place. In your WordPress admin, go to **Nemtly Booking → Bookings**. This is your central hub for seeing who has booked, when, and for which event.

<!-- screenshot: the main Bookings admin screen showing the full table -->

## The bookings table

Each row in the table is a single booking. The following columns help you scan and identify bookings at a glance:

| Column | What it shows |
|---|---|
| Booking ID | The unique reference number for the booking |
| Event Title | The event the booking is for (linked to the event) |
| Attendee Name | The name of the person who booked |
| Email | The attendee's email address (click to open your email app) |
| Status | The current booking status (see [Booking Statuses](booking-statuses.md)) |
| Date & Time | The scheduled date and time of the booking |
| Created At | When the booking was placed |
| Actions | View, Edit, Cancel, and Delete controls |

## Finding a specific booking

As your bookings list grows, the filter and search tools help you find what you need quickly.

<!-- screenshot: the filter and search bar above the bookings table -->

You can filter the list by:

| Filter | What it does |
|---|---|
| Event | Show only bookings for a single event |
| Date Range | Show bookings created or scheduled within a date range |
| Status | Show All, Confirmed, Pending, or Cancelled bookings |
| Keyword search | Search by attendee name, email, or booking notes |

Combine filters to narrow results precisely. For example, filter by a specific event and a status of "Pending" to see everyone still awaiting confirmation for that event.

## Viewing full booking details

The table gives you a summary, but each booking also has a detailed view. Click **View** in the Actions column to open the booking details in a sidebar or modal. This shows the complete information for the booking, including any custom field responses the attendee submitted.

<!-- screenshot: the booking details sidebar/modal with full information -->

## Exporting bookings to CSV

You can export your bookings to a CSV file, which is useful for reporting, accounting, or importing into another tool.

1. Apply any filters you want to export (for example, one event, or a date range).
2. Select the bookings to export, or export the full filtered set.
3. Choose the CSV export action.

The exported file reflects the filters you applied, so you can export a single event's bookings, a specific status, or a date range.

See [Cancel & Edit Bookings](cancel-edit-bookings.md) for how to change or remove bookings, and [Booking Statuses](booking-statuses.md) to understand what each status means.

## Related

- [Cancel & Edit Bookings](cancel-edit-bookings.md)
- [Booking Statuses](booking-statuses.md)
- [Customer Dashboard & Magic Links](customer-dashboard-magic-links.md)
