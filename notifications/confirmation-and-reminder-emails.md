---
product: nemtly-booking
section: notifications
audience: user
plugin_version: 2.6.0
---

# Confirmation and Reminder Emails

_What this covers: the automatic emails Nemtly Booking sends to customers and admins, and how to turn them on._

## What emails get sent

Nemtly Booking sends three types of email automatically. All of them are configured in one place: **Nemtly Booking → Settings → Emails**.

| Email type | Trigger | Recipient | Default | How to enable |
|---|---|---|---|---|
| **Booking confirmation** | Right after a successful booking | Customer | Enabled | Toggle on under **Nemtly Booking → Settings → Emails** |
| **Admin notification** | Whenever a new booking arrives | Configurable admin address | Enabled | Set the admin email and toggle on |
| **Reminder** | A set time before the event | Customer | Disabled | Enable and choose how early to send |

<!-- screenshot: Settings → Emails screen showing all three email types and their toggles -->

## Booking confirmation email

As soon as a customer completes a successful booking, Nemtly sends them a confirmation email containing the booking details: the event name, date and time, and location. This is enabled by default, so your customers receive it without any setup on your part.

## Admin notification email

You can have Nemtly notify you (or any address you choose) every time a new booking comes in. The recipient address is configurable in the same Emails settings screen, so you can route new-booking alerts to a shared inbox, an assistant, or your own address.

<!-- screenshot: Admin notification email address field in settings -->

## Reminder emails

Reminders are the best tool for reducing no-shows. When enabled, Nemtly automatically sends each attendee a reminder before the event starts. You choose how far in advance it fires — the default is **24 hours** before the event, but you can set it to any number of hours or days that fits your schedule.

To enable and schedule reminders:

1. Go to **Nemtly Booking → Settings → Emails**.
2. Turn the reminder toggle on.
3. Enter how many hours or days before the event the reminder should send.
4. Customize the subject and message (see [Customize Email Templates](customize-email-templates.md)).

<!-- screenshot: Reminder email settings showing the timing field and message editor -->

## How reminders run in the background

Reminders are sent automatically by WordPress cron — a built-in scheduled background job system. Once you enable reminders and set the timing, you do not need to do anything manual. Nemtly checks for upcoming events and sends reminders at the right time on its own.

> **Note:** WordPress cron runs when your site receives traffic. If your site is very low-traffic, reminders may be delayed. Your host may offer a "real" cron job as an alternative — check with them if timing is critical.

## How customers experience these emails

Customers receive clean, HTML-formatted emails with their booking details. The confirmation arrives immediately after booking, and (if you enable them) reminders arrive ahead of the event — giving attendees a gentle nudge so they show up prepared and on time.

## Related

- [Customize Email Templates](customize-email-templates.md)
- [Google Calendar Sync](../integrations/google-calendar-sync.md)
