---
product: nemtly-booking
section: troubleshooting
audience: user
plugin_version: 2.6.0
---

# Common Issues

_What this covers: the most frequent problems Nemtly Booking users run into, why they happen, and the steps to fix them._

<!-- screenshot: Nemtly Booking admin dashboard with the Settings and Bookings menu items visible in the WordPress sidebar -->

Most issues fall into four areas: display, bookings, emails, and integrations. Use the tables below to find your symptom, understand the likely cause, and follow the fix steps.

---

## Display issues (calendar or form not showing)

<!-- screenshot: A frontend event page where the booking calendar or form is missing or blank -->

| Problem | Likely Cause | How to Fix |
|---|---|---|
| Calendar or booking form does not appear on the page | The page does not actually contain the Nemtly block or shortcode, or the event is not published | Edit the page and confirm the Nemtly block/shortcode is present. Check that the event status is **Published**, not Draft. |
| Assets (scripts/styles) not loading — page looks unstyled or buttons do nothing | Caching plugin or browser is serving old files, or a security/optimization plugin is blocking scripts | Clear your caching plugin's cache and your browser cache. Temporarily deactivate optimization/security plugins to isolate the conflict. Check your browser console for failed resource errors (404s). |
| Old availability showing (past slots, wrong capacity) | Aggressive page caching is serving a stale snapshot of availability | Exclude your booking and calendar pages from your caching plugin. Contact your host or cache plugin docs for page-exclusion instructions. |

---

## Booking issues

<!-- screenshot: An event edit screen showing the Status, Date, Capacity, and Booking Cutoff fields -->

| Problem | Likely Cause | How to Fix |
|---|---|---|
| Booking form missing on a specific event page | The event is a Draft, the date has passed, the booking cutoff has elapsed, or the event is fully booked | Open the event in the editor. Set status to **Published**. Confirm the event date is upcoming. Review the booking cutoff and capacity settings. A fully booked event shows a waitlist or "Fully Booked" label. |
| A customer was double-booked into the same slot | Event type or capacity is set incorrectly | Nemtly prevents double-booking server-side. For one-on-one events, a booked slot is locked. For group events, the slot stays open until capacity is reached. Confirm the event type and capacity match your intent under the event's settings. |
| Past-date slots or odd timezone values appearing | WordPress site timezone and Nemtly timezone do not match | Go to **Settings → General** in WordPress and note the timezone. Then open **Nemtly Booking → Settings** and ensure the timezone matches. Verify a booking cutoff is configured so past slots are hidden. |

---

## Email issues

<!-- screenshot: Nemtly Booking → Settings → Emails tab showing reminder toggles and admin notification address -->

| Problem | Likely Cause | How to Fix |
|---|---|---|
| Confirmation or reminder emails never arrive | The WordPress mail function is unreliable on your host, the admin notification address is wrong, or reminders are not enabled | Open **Nemtly Booking → Settings → Emails**. Verify the admin notification address. Enable reminders and set the timing. If emails still fail, install a reputable SMTP plugin — this is a common WordPress best practice for reliable email delivery and applies to all plugins, not just Nemtly. |
| Reminders not sending at the expected time | Reminder timing is unset or the site cron is not firing | Confirm reminder timing in the email settings. Check with your host that WordPress scheduled tasks (cron) are running. |

---

## Integration issues

<!-- screenshot: Nemtly Booking → Settings screen showing the Google Calendar connect button and Stripe fields -->

| Problem | Likely Cause | How to Fix |
|---|---|---|
| Google Calendar sync failing | OAuth redirect URI mismatch or an expired token | Confirm the redirect URI `https://yoursite.com/wp-json/nemtly-booking/v1/google/callback` matches exactly in your Google Cloud Console. Then re-authenticate from **Nemtly Booking → Settings**. |
| Stripe payments not confirming | Webhook endpoint not registered, wrong signing secret, or site not publicly reachable | See the dedicated guide: [payments-not-confirming.md](./payments-not-confirming.md). |

---

## "Dependencies missing" admin notice

This notice only appears when the plugin is installed from source (for example, via Git) without running the dependency installation step. Most users who install from WordPress.org will never see it. If you do, the simplest fix is to install the plugin from WordPress.org instead. If you installed from source intentionally, run `composer install` in the plugin folder to fetch the required libraries.

---

## When to ask for help

If you have worked through the relevant table above and the problem persists, note the following before reaching out for support:

- The exact event or page where the issue occurs.
- What you expected to happen versus what actually happened.
- Any entries in your browser console or PHP error log.
- Whether the issue started after a change (a new plugin, a theme update, a host migration).

Having these details ready helps a supporter diagnose the issue quickly. For payment-specific problems, start with [payments-not-confirming.md](./payments-not-confirming.md) first — most payment issues trace back to webhook configuration.

---

## Related

- [payments-not-confirming.md](./payments-not-confirming.md)
- [../payments/stripe-webhooks-test-mode.md](../payments/stripe-webhooks-test-mode.md)
- [../payments/refunds-failed-payments.md](../payments/refunds-failed-payments.md)
- [../getting-started/installation.md](../getting-started/installation.md)
