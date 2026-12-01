---
product: nemtly-booking
section: integrations
audience: user
plugin_version: 2.7.0
---

# Google Meet Links

_What this covers: how Nemtly creates a Google Meet link for each booking on your online events, and how links behave when bookings change._

## What it does

For events that take place online, Nemtly can create a Google Meet link for you automatically. Each booking gets its link when it's confirmed, and the link appears:

- in the confirmation and reminder emails
- in the calendar file your customer adds to their calendar
- on the confirmation screen and in **My Bookings**, as a **Join meeting** button
- in the booking details in your admin
- in your own Google Calendar

There's nothing to paste and nothing to send by hand.

## Before you start

Meet links use the Google account you connected for [Google Calendar Sync](../integrations/google-calendar-sync.md). If you haven't connected Google yet, do that first. Until you do, the step shows a **Connect Google Calendar** link where the Meet option would be.

If a booking's staff member has connected their own Google Calendar in the [Team panel](../staff/team-panel.md), the meeting is created in their account instead, so they host it.

## Turning it on for an event

1. Open the event in **Nemtly Booking → Events** and go to the **Schedule & Location** step.
2. Choose **Virtual** (or **Hybrid**) as the location.
3. Under **Meeting link**, choose **Create a Google Meet link**.
4. Save the event.

<!-- screenshot: Schedule & Location step with Virtual selected and the "Create a Google Meet link" option chosen -->

If you'd rather use one fixed link for everything, such as a personal Zoom room, choose **Use my own link** and paste it in. Every booking for that event will get that link.

## How links are shared

| Event type | Who gets which link |
|---|---|
| One-on-one | Each booking gets its own private meeting |
| Group session | Everyone booked into the same session (same date, time and staff member) shares one meeting |
| Single event | Everyone attending shares one meeting. For repeating events, each date has its own |

## When bookings change

- **Pending bookings** (awaiting payment or your approval) get their link once they're confirmed.
- **Rescheduled:** the booking moves to the meeting for the new time, and your customer is emailed the new link.
- **Cancelled:** if other people are still booked into that session, the meeting stays. When the last person cancels, the meeting is removed from your Google Calendar.

## Troubleshooting

**A booking has no meeting link.** Google may have been unreachable when the booking was confirmed. Open the booking in **Nemtly Booking → Bookings** and click **Create link**. The booking itself is never affected by a Google problem.

**I see "Google Meet links paused".** Your Google connection has expired or been disconnected. Reconnect it under **Settings → Google Calendar**. Links that were already sent keep working.

**I deleted the meeting in Google Calendar by mistake.** The old link stops working. Click **Create link** on the affected bookings to make a new one.
