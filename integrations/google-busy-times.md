---
product: nemtly-booking
section: integrations
audience: user
plugin_version: 2.7.0
---

# Block Busy Times from Google Calendar

_What this covers: how Nemtly reads your Google Calendar so customers can't book times when you're already busy._

## What it does

Nemtly already adds bookings to your Google Calendar. With busy times on, it also works the other way: anything in your Google Calendar marked **Busy** (a dentist appointment, a meeting, a holiday) hides the overlapping booking times from customers.

## Before you start

Connect Google under **Settings → Integrations → Google Calendar** (see [Google Calendar Sync](../integrations/google-calendar-sync.md)). No new permission is needed.

## Turning it on

**Nemtly Booking → Settings → Integrations → Google Calendar**

| Setting | Default | What it does |
|---|---|---|
| Block times when I'm busy in Google | Off | Hides booking times that overlap a busy entry in Google |

<!-- screenshot: Integrations tab with the busy-times toggle -->

## Whose calendar counts

| Event | Calendar checked |
|---|---|
| Event with no staff | The Google account connected in Settings |
| Event with staff | Each staff member's own Google Calendar, if they've connected it in the [Team panel](../staff/team-panel.md). Each person's busy times only block their own slots |

A staff member who hasn't connected Google isn't blocked by anything in Google.

For the site's account, Nemtly checks its main calendar and the calendar bookings are synced to. For a staff member's own account, it checks their main calendar.

## What counts as busy

- Entries shown as **Busy** in Google block times. Entries shown as **Free** don't.
- All-day entries block the whole day only if they're marked **Busy**. Google marks all-day entries **Free** by default, so birthdays and reminders won't block anything.
- Bookings Nemtly itself added to Google aren't counted twice. Bookings added before you updated to this version may still count as busy until their date has passed.

## How up to date it is

Nemtly checks Google when a customer opens the booking times, and again just before the booking is saved. A change you make in Google shows within a few minutes.

## If Google can't be reached

Booking keeps working: times show as if busy times were off, and you see a notice in the admin. Nothing is lost, but a busy time may be bookable until Google is reachable again.
