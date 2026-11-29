---
product: nemtly-booking
section: bookings
audience: user
plugin_version: 2.6.0
---

# Booking Statuses

_What this covers: what each booking status means, what triggers it, and what your customer sees._

Every booking in Nemtly has one of four statuses. The status tells you where the booking is in its lifecycle, from the moment a customer submits it through to its final outcome. You can see and change statuses on the **Nemtly Booking → Bookings** screen.

## The four booking statuses

| Status | What it means | What triggers it | What the customer sees |
|---|---|---|---|
| **Pending** | Booking received but not yet confirmed | A new booking is placed and is awaiting payment or manual approval | Their booking is acknowledged but not yet locked in |
| **Confirmed** | Booking is locked in and counts toward the event's capacity | Payment completes, or an admin approves a pending booking | Their booking is confirmed and their spot is reserved |
| **Cancelled** | Booking called off by you or the customer | You cancel the booking, or the customer self-cancels within the allowed window | Their booking is no longer active and the slot is freed |
| **Rejected** | Booking declined by the admin | You reject a booking that did not meet your requirements | Their booking request was not accepted |

<!-- screenshot: the Status column on the bookings table showing a mix of statuses -->

## What "Pending" means

A pending booking has been received but is not yet locked in. This usually happens for one of two reasons:

- **Awaiting payment** — the customer has started the booking but payment has not completed yet.
- **Awaiting approval** — the event holds this kind of booking for your approval (see below). The Bookings screen shows **Awaiting approval** under the status.

Pending bookings hold their time just like confirmed ones: nobody else can book that slot while it waits.

## Holding bookings for your approval

You choose which bookings wait for you, by how they're paid:

| Tick | What happens |
|---|---|
| **Free bookings** | A free booking arrives as Pending and waits for you |
| **Offline payments** | A booking paid offline (bank transfer, cash) waits for you. Approving it confirms it even if you haven't marked the payment as received yet |
| **Card payments** | The customer pays by card first, then the booking waits for you. If you reject it, the card payment is refunded in full |

Set the default in **Settings → Booking Form → New bookings** (nothing is ticked out of the box). Any event can choose differently: in the event editor's **Booking** step, switch on **Choose which bookings wait for approval** and tick its own boxes. Bookings you create yourself from the admin are never held.

While a booking waits, the customer sees "Request received!" and gets an email saying it isn't confirmed yet. You get an **Awaiting your approval** email with a link to the booking. Requests never expire on their own.

To decide, open **Nemtly Booking → Bookings**, find the booking marked **Awaiting approval**, and open its menu:

- **Approve** confirms it. The customer gets the usual confirmation email.
- **Reject** asks for an optional reason, frees the time, and emails the customer that the request wasn't accepted, with your reason. A card payment is refunded automatically; if the refund fails you're told to refund it in Stripe. A payment you received offline is not refunded for you.

Changing the ticks later doesn't touch requests that are already waiting.

<!-- screenshot: Settings → Booking Form → New bookings with the three checkboxes -->
<!-- screenshot: the Reject dialog on the Bookings screen -->

## How status changes affect availability

Status changes take effect immediately on your frontend availability. The most important example is cancellation: the moment a booking is cancelled, its slot becomes bookable again for someone else. The system prevents double-booking on its own, so you do not need to manage this manually.

Pending bookings keep their time, so moving a booking from Confirmed back to Pending does not free it. Cancelling or rejecting it does.

## Changing a status manually

You can change a booking's status at any time from the bookings screen. Common reasons to do this include:

- Confirming a pending booking after manual review.
- Cancelling a booking at a customer's request.
- Rejecting a booking that does not meet your requirements.

See [Cancel & Edit Bookings](cancel-edit-bookings.md) for step-by-step instructions.

## Related

- [Manage Bookings](manage-bookings.md)
- [Cancel & Edit Bookings](cancel-edit-bookings.md)
- [Customer Dashboard & Magic Links](customer-dashboard-magic-links.md)
