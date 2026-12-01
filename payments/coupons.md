---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.7.0
---

# Coupons

_What this covers: creating discount codes, limiting who can use them, and what customers see when they apply one._

## What it does

A coupon is a code, such as **SUMMER20**, that customers type when they book to get money off. You decide how much it's worth, when it works, how many times it can be used, and which events it applies to.

Coupons only apply to paid events. One coupon can be used per booking.

## Turning coupons on

**Nemtly Booking → Settings → Payment → Coupons**: switch on **Enable coupons**. Until you do, the coupon field doesn't appear on booking forms.

## Creating a coupon

1. Go to **Nemtly Booking → Coupons** and click **Add New**.
2. Type a code, or click **Generate** for a random one.
3. Fill in the settings below.
4. Click **Save coupon**.

<!-- screenshot: Add coupon form -->

| Setting | Default | What it does |
|---|---|---|
| Code | — | What customers type. Letters, numbers and hyphens; always shown in capitals. Must be unique |
| Description | Empty | A note for you. Customers never see it |
| Discount type | Percentage | **Percentage** off, or a **fixed amount** off |
| Discount value | — | For example 20 (%) or 10 ($) |
| Start date | Empty | The first day the code works. Empty means it works straight away |
| Expiry date | Empty | The last day the code works. Empty means it never expires |
| Total uses | Unlimited | How many bookings in total can use the code |
| Uses per customer | 1 | How many times one email address can use it |
| Minimum price | None | The code only works on bookings at or above this price |
| Maximum discount | None | A cap for percentage coupons, for example "20% off, up to $50" |
| Events | All events | Limit the code to some events |
| Categories | All categories | Limit the code to events in some categories |
| Active | On | Switch off to pause the code without deleting it |

## The coupon list

**Nemtly Booking → Coupons** lists every code with its type, value, uses so far (for example **34 / 100**), expiry date and status: **Active**, **Inactive**, **Expired**, **Scheduled** or **Used up**.

<!-- screenshot: Coupons list -->

## What your customer sees

On the booking form, above the payment section, there's a **Coupon code** field with an **Apply** button. When the code works, the form shows the price, the discount and the new total. Your customer can click **Remove** to take it off.

If the code doesn't work, a short message says why, for example "This coupon has expired" or "This coupon doesn't apply to this event".

<!-- screenshot: booking form with a coupon applied -->

The confirmation email, [invoice](tax-and-invoices.md) and the booking in **Nemtly Booking → Bookings** all show the code and the discount.

## With deposits and tax

- The coupon comes off first. A [deposit](deposits.md) is then worked out on the discounted price.
- If you charge [tax](tax-and-invoices.md), tax is worked out on the discounted price.

## When a booking is cancelled

The use is given back: the coupon's count goes down by one, and the customer can use it again if their limit allows.
