---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.7.0
---

# Deposits and Balance Payments

_What this covers: how to take part of the price when someone books and collect the rest later, by payment link or at your venue._

## What it does

A deposit holds a booking with part of the price. Your customer pays, say, 25% when they book, and the rest (the **balance**) later. Deposits cut no-shows: people who've paid something tend to turn up.

With deposits on:

- At checkout, your customer sees the deposit and, if you allow it, can choose to pay the full price instead.
- Before the session, Nemtly emails them a link to pay the balance online.
- If they pay at your venue instead, you record the payment yourself.

Deposits work for events paid by card (Stripe). They don't apply to free events or to events that only take offline payment.

## Turning deposits on for every event

**Nemtly Booking → Settings → Payment → Deposits**

| Setting | Default | What it does |
|---|---|---|
| Take a deposit | Off | Turns deposits on for all paid events. You can change it per event |
| Deposit type | Percentage | **Percentage** of the price, or a **fixed amount** |
| Deposit amount | 25% | How much is paid at booking. A fixed deposit larger than the price is capped at the price |
| Customers can pay in full | On | Shows a **Pay in full** choice next to **Pay deposit** at checkout |
| Send the balance link | 3 days before | When Nemtly emails the link to pay the balance. Set to 0 to send it with the confirmation |
| Deposit is non-refundable | Off | Keeps the deposit when a booking is cancelled. See [Cancellations and refunds](#cancellations-and-refunds) |

<!-- screenshot: Settings → Payment with the Deposits section open -->

## Different rules for one event

1. Open the event in **Nemtly Booking → Events** and go to the **Booking** step.
2. Under **Deposit**, choose:
   - **Use global setting** (the default)
   - **No deposit**: customers pay the full price
   - **Custom**: set the type, amount, pay-in-full choice and refund rule for this event only
3. Save the event.

<!-- screenshot: Booking step with Deposit set to Custom -->

## What your customer sees

At checkout, below the price:

- **Pay deposit now: $20.00** (the balance of $60.00 is due later)
- **Pay in full: $80.00** (if you allow it)

If a coupon is used, the deposit is worked out on the discounted price. If you charge tax, the deposit includes its share of the tax. The confirmation email and **My Bookings** show what's been paid and what's still due.

<!-- screenshot: booking form with Pay deposit / Pay in full choices -->

## Collecting the balance

### Online, by payment link

Nemtly emails your customer a **Pay balance** link at the time you chose. The same button appears on the booking in **My Bookings**. The link keeps working after the session starts, so you can still collect.

To send the link again, open the booking in **Nemtly Booking → Bookings** and click **Send balance link**.

### At your venue

When your customer pays in cash or by card in person:

1. Open the booking in **Nemtly Booking → Bookings** (or in the [Team panel](../staff/team-panel.md), if you're a manager).
2. Click **Record payment**.
3. Enter the amount and choose how it was paid (**Cash**, **Card**, **Other**).

The booking shows **Paid in full** once nothing is left to pay, and the customer's [invoice](tax-and-invoices.md) is updated.

### If the balance isn't paid

Nothing happens automatically: the booking stays confirmed. In **Nemtly Booking → Bookings**, filter by **Balance due** to see who still owes money.

## Cancellations and refunds

What happens to the money when a booking is cancelled depends on your **Refund on cancellation** setting under **Settings → Cancel & Reschedule** (see [Attendee Self-Cancellation](../bookings/attendee-cancellation.md)):

| Refund setting | Deposit is refundable | Deposit is non-refundable |
|---|---|---|
| Handle it myself | No automatic refund. You're emailed the amount paid | No automatic refund. You're emailed the amount you could refund (everything except the deposit) |
| Refund in full automatically | Everything paid is refunded through Stripe | Only the balance paid is refunded; the deposit is kept |
| No refunds | Nothing is refunded | Nothing is refunded |

Only customer cancellations follow this setting. When you cancel a booking yourself, nothing is refunded automatically. Money paid offline or at your venue is never refunded automatically.

To refund by hand, open the payment in **Nemtly Booking → Payments** and click **Refund**: all of it, or an amount you choose. It goes back through Stripe, and the booking stays as it is. Card payments refunded this way aren't refunded a second time if the booking is cancelled later.

Rescheduling keeps every payment on the booking.

If the deposit is non-refundable, your customer is told so at checkout and in the confirmation email.

## Emails

Nemtly sends these automatically. Their wording can't be changed in Settings yet.

| Email | Sent to | When |
|---|---|---|
| Balance due | Customer | At the time set in **Send the balance link**, or when you click **Send balance link** |
| Balance paid | Customer and you | When the balance is paid online or recorded |
| Refund needed | You | A customer cancelled a card booking and nothing was refunded automatically |

Confirmation emails also show what's been paid, the balance due and the **Pay online** link.

Placeholders you can use in your own email templates: `{payment_summary}`, `{amount_paid}`, `{balance_due}` and `{balance_payment_link}`.
