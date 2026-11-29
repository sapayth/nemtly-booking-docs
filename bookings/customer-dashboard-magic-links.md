---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.0
---

# Customer Dashboard & Magic Links

_What this covers: how to give your customers a self-service "My Bookings" page using passwordless magic links._

Customers often want to look up their bookings without creating an account or remembering a password. Nemtly's customer dashboard solves this with a magic-link login that is simple to set up and frictionless for your customers to use.

## Setting up the "My Bookings" page

You only need to do this once. The dashboard is driven by a single shortcode.

1. In your WordPress admin, go to **Pages → Add New**.
2. Give the page a name, such as "My Bookings".
3. Add the `[nemtly_booking_dashboard]` shortcode to the page content.
4. Publish the page.

That is the entire setup. The shortcode renders a self-service portal wherever you place it.

<!-- screenshot: a new WordPress page with the [nemtly_booking_dashboard] shortcode in the editor -->

You can add this page to your navigation menu so customers can find it easily, and link to it from your booking confirmation emails.

## How the magic-link login works

The dashboard does not require customers to have a WordPress account or a password. Instead, it uses a one-time magic link sent by email. The flow is:

1. The customer visits your "My Bookings" page.
2. They enter their email address.
3. They receive a **magic link** in their inbox, which is a one-time login link.
4. They click the link and are logged in for **24 hours**.

No password, no account creation, no friction. The link is single-use and expires after 24 hours, so it is both convenient and secure.

<!-- screenshot: the customer-facing email entry form on the My Bookings page -->

## What customers can do in the dashboard

Once logged in via the magic link, customers can:

- View all their **past and upcoming bookings** in one place.
- **Cancel** a booking, if your settings allow self-cancellation within the notice period you have configured.

The dashboard gives customers everything they need to manage their own bookings without contacting you.

<!-- screenshot: the customer dashboard showing a list of upcoming and past bookings -->

## Why magic links instead of accounts

Most booking plugins force customers to create an account just to view their bookings. That extra step causes many people to abandon the process entirely. The magic-link approach removes that barrier:

- **No account required.** Customers do not have to sign up or choose a password.
- **No password to forget.** There is nothing to remember and nothing to reset.
- **Lower abandonment.** Because the path to viewing a booking is short, more customers complete it.

This means fewer support requests from customers asking how to see their bookings, and a smoother experience overall.

## Enabling customer self-cancellation

If you want customers to be able to cancel their own bookings from the dashboard, enable self-cancellation in your settings and set a notice period. The notice period controls how close to the booking time a customer is still allowed to cancel. When a customer cancels, the slot frees up immediately for others to book, just as it does when you cancel from the admin.

See [Cancel & Edit Bookings](cancel-edit-bookings.md) for more on what happens to availability when a booking is cancelled.

## Related

- [Manage Bookings](manage-bookings.md)
- [Cancel & Edit Bookings](cancel-edit-bookings.md)
- [Booking Statuses](booking-statuses.md)
