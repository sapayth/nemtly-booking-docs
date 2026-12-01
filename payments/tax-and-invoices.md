---
product: nemtly-booking
section: payments
audience: user
plugin_version: 2.7.0
---

# Tax and Invoices

_What this covers: charging one tax rate (such as VAT or GST) on paid bookings, and the PDF invoice your customers get._

## Tax

### Turning tax on

**Nemtly Booking → Settings → Payment → Tax**

| Setting | Default | What it does |
|---|---|---|
| Charge tax | Off | Adds tax to every paid booking |
| Tax name | Tax | The label customers see, for example **VAT** or **GST** |
| Tax rate | 0% | One rate for the whole site, for example 10 |
| Prices entered with tax | No | **No:** tax is added on top of your event prices at checkout. **Yes:** your prices already include tax, and Nemtly shows how much of the price is tax |
| Tax number | Empty | Your VAT, GST or ABN number. Shown on invoices |

<!-- screenshot: Settings → Payment with the Tax section open -->

There's one rate for the whole site. You can't set different rates per event or per country.

### What your customer sees

With **Prices entered with tax: No**, a $100 event with 10% GST shows:

- Price: $100.00
- GST (10%): $10.00
- **Total: $110.00**

With **Prices entered with tax: Yes**, the same $100 event shows **Total: $100.00, includes GST of $9.09**.

Coupons are taken off before tax is worked out. If you take [deposits](deposits.md), each payment includes its share of the tax.

## Invoices

Every paid booking gets one PDF invoice, made automatically: there's nothing to create or send by hand. It's built fresh each time it's emailed or downloaded, so it always shows the latest payments. It shows your business details, your customer's details, what was booked, the price, any coupon, tax, every payment made, and what's still due.

### Setting up your invoice

**Nemtly Booking → Settings → Payment → Invoices**

| Setting | Default | What it does |
|---|---|---|
| Send invoices | On | Attaches the invoice to emails (see below). Customers can download it from **My Bookings** either way |
| Business name | Your site title | Shown at the top of the invoice |
| Business address | Empty | Shown under your business name |
| Logo | Your site logo | Shown at the top of the invoice. PNG, JPG or GIF |
| Customer address field | None | If your booking form asks for an address, choose that question here and the answer appears on the invoice. Only short and long text questions from **Settings → Booking Form** are listed |
| Invoice number prefix | INV- | Added before the booking number, for example **INV-1042** |
| Footer note | Empty | Text at the bottom, such as payment terms or a thank-you |

<!-- screenshot: Settings → Payment with the Invoices section and a preview -->

Click **Preview invoice** to see a sample with your details. The preview uses your saved settings, so save first.

### Where invoices appear

| Where | What happens |
|---|---|
| Confirmation emails | The invoice is attached as a PDF |
| Balance paid email | The updated invoice is attached |
| My Bookings | Your customer can click **Download invoice** on any paid booking |
| Nemtly Booking → Bookings | Open a booking to **Download invoice** or **Resend invoice**. Resending emails the customer the current invoice |

### How the invoice changes

There's one invoice per booking, and it's kept up to date:

- **Deposit paid:** the invoice shows the deposit as paid and the balance as due.
- **Balance paid:** the invoice shows **Paid in full**.
- **Offline payment, not yet received:** the invoice shows the full amount as due.
- **Refunded:** the refund appears as its own line.

The invoice number stays the same throughout. Invoice numbers follow your booking numbers, so they aren't one unbroken sequence. Check whether that meets the rules where you trade.

Free bookings don't get an invoice.
