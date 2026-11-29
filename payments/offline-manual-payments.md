---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.6.0
---

# Offline and Manual Payments

_What this covers: accepting payment outside of Stripe (cash, bank transfer, or check) by giving customers instructions at checkout and recording the payment by hand._

## When to use offline payments

Offline (manual) payment is useful when a card payment does not fit the situation, for example:

- In-person events where attendees pay at the door.
- Clients you invoice separately.
- Bank transfers or checks you process manually.

With this option enabled, the customer completes the booking form and sees your custom instructions instead of the Stripe checkout. You then mark the booking paid once you actually receive the money.

## Step 1: Enable offline payment

Go to **Nemtly Booking → Settings → Payments** and enable the **offline / manual payment** option.

<!-- screenshot: Settings → Payments showing the offline/manual payment toggle turned on -->

## Step 2: Write the instructions customers see

In the offline payment settings, write the instructions that appear at checkout. These should tell the customer exactly how to pay, for example:

- For bank transfer: your bank name, account name, account number, and reference to use.
- For cash: where and when to pay (e.g., "Pay at the door on arrival").
- For check: who to make it payable to and the mailing address.

Keep the instructions short and specific. The customer will see this text on the booking confirmation screen.

<!-- screenshot: Offline payment instructions text field with example content -->

Save your changes.

## Step 3: The customer completes the booking

When a customer books an event with offline payment selected, they submit the form and immediately see your instructions. The booking is created in a **pending** state — it is not treated as paid until you mark it.

## Step 4: Manually mark a booking paid

Once you receive the money (cash, transfer, or check):

1. Go to **Nemtly Booking → Bookings**.
2. Open the relevant booking.
3. Update its payment status to **paid** (and booking status to **confirmed** if appropriate).

<!-- screenshot: Booking detail screen with the manual payment-status control highlighted -->

The booking record now reflects that payment was received outside of Stripe.

## Important notes

- Offline payments rely on you to reconcile them. Nemtly does not verify that the funds arrived.
- You can offer Stripe and offline payment side by side; the customer chooses at checkout.
- Free events (price 0) skip payment entirely, so neither Stripe nor offline instructions are shown.

## Related

- [Connecting Stripe](./connect-stripe.md)
- [Refunds and Failed Payments](./refunds-failed-payments.md)
- [Webhooks and Test Mode](./stripe-webhooks-test-mode.md)
- [Booking Statuses Explained](../bookings/booking-statuses.md)
