---
product: nemtly-booking
section: getting-started
audience: user
plugin_version: 2.6.0
---

# Usage Tracking (Telemetry)

Nemtly Booking can send anonymous diagnostic and usage information to help us understand how the plugin is used across different environments and prioritize improvements. **This is completely optional** — you decide during setup or from the activation notice, and nothing about your customers, bookings, or content is ever sent.

## How it works

You are asked for permission in one of two places:

**During the setup wizard** — the Notifications step has a **"Help make Nemtly Booking even more awesome"** switch. It is on by default; a **"What we collect"** link expands the full list before you continue. Leaving it on shares diagnostic data; turning it off opts you out. Either choice is remembered, so the activation notice below won't ask again.

**From the activation notice** — if you skip the wizard, an admin notice asks whether you'd like to share diagnostic data. You'll see two buttons:

- **Allow** — opts you in. A usage report is sent immediately, then refreshed roughly once a week.
- **No thanks** — opts you out. No data is ever sent.

The notice also has a **"what we collect"** link that expands an inline list of exactly what is included before you decide.

<!-- screenshot: telemetry opt-in admin notice with "what we collect" expanded -->

## What is collected

Only if you opt in — by leaving the wizard switch on or clicking **Allow** — the following is shared:

- WordPress version
- PHP version
- MySQL / MariaDB version
- Nemtly Booking plugin version
- Active plugins list
- Inactive plugins list
- Active theme name
- Installed themes list
- Site language (locale)
- Site URL
- Plugin name

No personal data about your customers, bookings, payments, or event content is ever transmitted.

## Opting out later

You can withdraw consent at any time. If you opted in and change your mind, contact support or use the opt-out link from the original notice. Deactivating the plugin also stops all reporting.

## Deactivation feedback

When you deactivate Nemtly Booking, you may be shown a short, optional survey asking why. Answering is entirely voluntary and helps us fix problems and improve the plugin. You can skip it and deactivate immediately.

## For developers

The telemetry behavior is fully filterable. These filters are available:

- `nemtly_booking_telemetry_server_url`
- `nemtly_booking_telemetry_terms_url`
- `nemtly_booking_telemetry_policy_url`
- `nemtly_booking_telemetry_data`
- `nemtly_booking_deactivate_reasons`
