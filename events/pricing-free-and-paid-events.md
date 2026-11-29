---
product: nemtly-booking
section: events
audience: user
plugin_version: 2.6.0
---

# Pricing: Free and Paid Events

_What this covers: how to set a price, how currency is determined, how free events work, and how the price appears to customers._

Every event can be free or paid. You control this with a single Price field on the Booking & Pricing step.

## How to set a price

1. Open your event at **Nemtly Booking → Events** (or create a new one at **Add New**).
2. Go to the **Booking & Pricing** step.
3. Enter the price in the **Price** field.

| Price value | Result |
|---|---|
| A positive amount (e.g., 25) | A paid event. Customers go through the payment step before their booking is confirmed. |
| 0 or blank | A free event. The payment step is skipped entirely. Customers book directly. |

<!-- screenshot: Price field on the Booking & Pricing step -->

## Currency

The currency symbol comes from your plugin settings at **Nemtly Booking → Settings** and defaults to `$`. You do not set the currency per event — it inherits the global setting.

To change the currency for all events, update it in Settings. There is no per-event currency.

## How the price displays to customers

- **Paid events** show the amount (e.g., $25).
- **Free events** (price 0 or blank) display as "Free".

Customers always see the price clearly on the booking form before they commit.

## Accepting payments

Paid events require a connected payment gateway. Nemtly Booking uses Stripe. Before you can charge customers, connect your Stripe account.

See [../payments/connect-stripe.md](../payments/connect-stripe.md) for step-by-step setup.

## Free events and payment

When an event is free, the checkout/payment step is removed from the customer experience entirely. No payment information is requested, and the booking is created immediately on confirmation. This keeps free event registration fast and frictionless.

## Can I offer coupons or discount codes?

Coupons and discount codes are **not available**. Pricing is a flat amount per event. If you need a promotional price, set the event price directly for the duration of the promotion.

## Can I charge different prices per attendee?

No. Each event has a single price that applies to every booking. If you need tiered pricing (e.g., early bird vs regular), create separate events or adjust the price at different times.

## Can I change the price after publishing?

Yes. Edit the event and update the Price field. New bookings use the updated price. Existing bookings are not affected.

## Related

- [Capacity, Waitlist, and Cutoff](./capacity-waitlist-cutoff.md)
- [Event Types Explained](./event-types-explained.md)
- [Create a One-on-One Appointment](./create-appointment-one-on-one.md)
- [../payments/connect-stripe.md](../payments/connect-stripe.md)
