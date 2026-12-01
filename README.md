# Nemtly Booking Documentation

User documentation for [Nemtly Booking](https://wordpress.org/plugins/nemtly-booking/), a free WordPress plugin for event and appointment bookings. Every article is written for a WordPress site owner. No coding knowledge is needed.

These docs describe released features only. They are also the knowledge base for the Nemtly support assistant.

## What Nemtly Booking does

Nemtly Booking includes, with no paid add-ons:

- Three event types: private appointments, group classes, and single events
- Real-time availability with auto-generated time slots
- Built-in **Stripe** payments (cards, Apple Pay, Google Pay) plus offline/manual payment
- Automated confirmation and reminder emails
- **Google Calendar** sync
- A passwordless customer dashboard (magic-link login)
- Gutenberg blocks, an Elementor widget, and shortcodes for any page builder

## Where to start

1. [Install and activate](getting-started/installation.md)
2. [Check system requirements](getting-started/system-requirements.md)
3. [Run the setup wizard](getting-started/setup-wizard.md)
4. [Quick start: your first booking](getting-started/quick-start-first-booking.md)

## All articles

### Getting Started
- [Installation](getting-started/installation.md)
- [System Requirements](getting-started/system-requirements.md)
- [Setup Wizard](getting-started/setup-wizard.md)
- [Quick Start: First Booking](getting-started/quick-start-first-booking.md)
- [Usage Tracking](getting-started/usage-tracking.md)

### Events
- [Event Types Explained](events/event-types-explained.md)
- [Create a One-on-One Appointment](events/create-appointment-one-on-one.md)
- [Create a Group Class](events/create-group-class.md)
- [Create a Single Event](events/create-single-event.md)
- [Availability and Time Slots](events/availability-and-time-slots.md)
- [Pricing: Free and Paid Events](events/pricing-free-and-paid-events.md)
- [Capacity, Waitlist, and Cutoff](events/capacity-waitlist-cutoff.md)
- [Categories and Tags](events/categories-and-tags.md)

### Display
- [Add a Booking Form to a Page](display/add-booking-form-to-page.md)
- [Event Calendar Block](display/event-calendar-block.md)
- [Event List Block](display/event-list-block.md)
- [Nemtly Blocks Reference](display/nemtly-blocks-reference.md)
- [Shortcodes and Page Builders](display/shortcodes-and-page-builders.md)
- [Elementor Widgets](display/elementor-widgets.md)
- [Per-Event Styling](display/per-event-styling.md)

### Bookings
- [Manage Bookings](bookings/manage-bookings.md)
- [Cancel and Edit Bookings](bookings/cancel-edit-bookings.md)
- [Booking Statuses Explained](bookings/booking-statuses.md)
- [Customer Dashboard and Magic Links](bookings/customer-dashboard-magic-links.md)
- [Attendee Lists](bookings/attendee-list.md)
- [Attendee Self-Cancellation](bookings/attendee-cancellation.md)
- [Attendee Self-Rescheduling](bookings/attendee-rescheduling.md)

### Payments
- [Connecting Stripe](payments/connect-stripe.md)
- [Webhooks and Test Mode](payments/stripe-webhooks-test-mode.md)
- [Offline and Manual Payments](payments/offline-manual-payments.md)
- [Refunds and Failed Payments](payments/refunds-failed-payments.md)
- [Coupons](payments/coupons.md)
- [Deposits and Balance Payments](payments/deposits.md)
- [Tax and Invoices](payments/tax-and-invoices.md)

### Notifications
- [Confirmation and Reminder Emails](notifications/confirmation-and-reminder-emails.md)
- [Customize Email Templates](notifications/customize-email-templates.md)

### Integrations
- [Google Calendar Sync](integrations/google-calendar-sync.md)
- [Block Busy Times from Google Calendar](integrations/google-busy-times.md)
- [Google Meet Links](integrations/google-meet-links.md)

### Staff
- [Team Panel for Staff and Managers](staff/team-panel.md)

### Troubleshooting
- [Common Issues](troubleshooting/common-issues.md)
- [Payments Not Confirming](troubleshooting/payments-not-confirming.md)

## Changelog

### 2.7.0

* New - Coupons at checkout
* New - Site-wide tax rate
* New - Deposits, with an emailed link to pay the balance
* New - Record payments taken at the venue
* New - Refunds on cancellation, and manual refunds
* New - PDF invoices for paid bookings
* New - Google Calendar busy times block booking slots
* New - Staff can connect their own Google Calendar
* New - Google Meet links for online events
* New - Staff time off
* New - Team panel for staff and managers, outside wp-admin
* New - "Watch how" tutorial links in the admin
* New - Customers can cancel their own bookings
* New - Designs for the Nemtly Events block
* New - Event Duration block
* Fix - Reminder emails send again
* Fix - Group class seats are counted correctly, and the last seat can't be booked twice
* Fix - Google Calendar connects first time and uses the chosen calendar
* Fix - Duplicated events keep all their settings
* Fix - The Book Now popup no longer closes on its own
* Fix - Booking Trigger block colors and the Event Card Grid pattern
* Fix - Tighter permission checks on the REST API

Earlier releases: see the [plugin changelog](https://wordpress.org/plugins/nemtly-booking/#developers).

## Common questions

- **Can I take free bookings?** Yes. Set the event price to 0 and the payment step is skipped. See [Pricing](events/pricing-free-and-paid-events.md).
- **Can I use Nemtly with Elementor, Divi, or other page builders?** Yes. See [Shortcodes and Page Builders](display/shortcodes-and-page-builders.md) and [Elementor Widgets](display/elementor-widgets.md).
- **Do customers need an account to book?** No. Booking needs only a name and email. The optional customer dashboard uses passwordless magic links. See [Customer Dashboard](bookings/customer-dashboard-magic-links.md).
- **Can customers cancel or reschedule their own bookings?** Yes, when you allow it. See [Attendee Self-Cancellation](bookings/attendee-cancellation.md) and [Attendee Self-Rescheduling](bookings/attendee-rescheduling.md).
- **Does it sync with Google Calendar?** Yes, built in. See [Google Calendar Sync](integrations/google-calendar-sync.md).
- **Is PayPal supported?** No. Stripe and offline/manual payment are the available methods.
- **Are discount or coupon codes available?** No.
- **A customer paid but the booking isn't confirmed.** See [Payments Not Confirming](troubleshooting/payments-not-confirming.md).

## Article format

Each article starts with a short metadata block:

```yaml
---
product: nemtly-booking
section: payments        # the folder the article lives in
audience: user
plugin_version: 2.6.0    # the release the article was last checked against
---
```

Writing rules:

- Audience: a non-technical WordPress site owner.
- No code snippets. Shortcodes such as `[nemtly_calendar]` are fine because they are user instructions.
- Menu paths in bold: **Nemtly Booking → Settings → Payments**.
- Tables for settings and reference lists.
- Screenshot placeholders as HTML comments: `<!-- screenshot: description -->`.
- No emojis.
- Released features only. When something isn't supported, say so plainly. Don't promise future features.

## License

[CC BY 4.0](LICENSE). You may share and adapt this documentation, including for training or grounding AI models, with attribution to Nemtly Booking.
