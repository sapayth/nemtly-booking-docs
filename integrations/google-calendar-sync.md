---
product: nemtly-booking
section: integrations
audience: user
plugin_version: 2.7.0
---

# Google Calendar Sync

_What this covers: how Nemtly Booking's built-in Google Calendar sync works, how to set it up, and how to fix common problems._

## What sync does

Nemtly Booking includes **built-in Google Calendar sync** — no add-on or extra purchase required (many competing plugins charge extra for this). Once connected, sync happens automatically in the background:

- When a booking is **confirmed** in Nemtly, it automatically appears on your Google Calendar.
- When a booking is **rescheduled** in Nemtly, the matching Google Calendar event moves to the new time.
- When a booking is **cancelled** in Nemtly, the matching Google Calendar event is removed automatically.

Events you add directly in Google Calendar don't change your Nemtly bookings. To stop customers booking times you're busy in Google, turn on [busy times](google-busy-times.md). Staff can also connect their own Google Calendar, and [Google Meet links](google-meet-links.md) can be added to online events.

Set it up once and it keeps working without any manual effort.

<!-- screenshot: Nemtly settings screen showing the Google Calendar connection status -->

## Setup overview

Setup happens in two places: Nemtly's settings and the Google Cloud Console (a one-time task). You will create Google credentials, copy them into Nemtly, and then connect your Google account.

The full path lives at **Nemtly Booking → Settings** under the Google Calendar section.

## Step-by-step setup

### Part 1 — Create Google credentials (one-time)

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and **create a project** (or pick an existing one).
2. In that project, **enable the Google Calendar API**.
3. Go to **Credentials** and create **OAuth 2.0 credentials** of type **Web application**.
4. Copy the **Client ID** and **Client Secret** that Google generates.

<!-- screenshot: Google Cloud Console — Credentials screen with OAuth client ID and secret -->

5. Under **Authorized redirect URIs** for that credential, add the redirect URI shown in Nemtly settings. It follows this format:

```
https://yoursite.com/wp-json/nemtly-booking/v1/google/callback
```

Replace `yoursite.com` with your real domain. Make sure to use `https://` and match your exact site address.

### Part 2 — Connect in Nemtly

1. Go to **Nemtly Booking → Settings** and find the Google Calendar section.
2. Paste in the **Client ID** and **Client Secret** from step 4 above.
3. Save the settings.
4. Click **Connect** to authorize your Google account. You will be taken to Google to approve the connection, then returned to your site.

<!-- screenshot: Nemtly Google Calendar settings fields for Client ID, Secret, and the Connect button -->

That is it — sync runs automatically from this point on.

## Confirmation of sync direction

| Action in Nemtly | What happens in Google Calendar |
|---|---|
| Booking confirmed | Event created automatically |
| Booking rescheduled | Event moved to the new time |
| Booking cancelled | Event removed automatically |

<!-- screenshot: Example of a confirmed booking appearing on a Google Calendar grid -->

## Troubleshooting

Sync problems almost always come from one of two causes.

### Redirect URI mismatch

The redirect URI in Google Cloud Console must match the one shown in Nemtly **exactly** — including `https://`, no trailing slash, and the correct domain. Even a small difference blocks the connection. Re-copy the URI from Nemtly settings and paste it into Google if you are unsure.

### Expired or revoked token

If sync was working and has stopped, the authorization token may have expired. Go to **Nemtly Booking → Settings**, disconnect, and click **Connect** again to re-authenticate your Google account.

### Still not syncing?

- Confirm the Google Calendar API is still enabled in your Google Cloud project.
- Check that the OAuth credential type is **Web application** (not Desktop or other).
- Verify your site is reachable over `https://`.

## What about other integrations?

Other integrations — such as WooCommerce, FluentCRM, and Zoom — are **not available**. Google Calendar is the supported integration.

## Related

- [Confirmation and Reminder Emails](../notifications/confirmation-and-reminder-emails.md)
- [Customize Email Templates](../notifications/customize-email-templates.md)
