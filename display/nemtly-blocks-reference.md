---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Nemtly Blocks Reference

_What this covers: a quick lookup table for the smaller content blocks — Event Date, Event Location, Event Price, and Booking Trigger — including their attributes, defaults, and example output._

<!-- screenshot: A single event template showing the Event Date, Event Location, Event Price, and Booking Trigger blocks all placed together -->

The plugin ships with four single-event content blocks. These are designed to be placed inside the **Single Event template** or a **Query Loop** (such as the Nemtly Events block) to display pieces of event information.

## Block reference

| Block | Purpose | Attributes | Defaults |
|---|---|---|---|
| **Event Date** | Shows start date, time, and optionally end time | `format` (date string), `showTime` (boolean), `showIcon` (boolean) | `format` = site default, `showTime` = true, `showIcon` = true |
| **Event Location** | Shows the location string | `showIcon` (boolean) | `showIcon` = true |
| **Event Price** | Shows the price | none | inherits currency setting (default `$`) |
| **Booking Trigger** | Renders a button that opens the booking modal | `text` (string) | `text` = "Book Now" |

## Event Date

Displays the start date, optionally the time, and optionally an end time. A calendar icon appears when `showIcon` is on.

- **`format`** — a PHP date format string. Leave empty to use your site's default date format.
- **`showTime`** — when true, the start time (and end time, if set) appears.
- **`showIcon`** — when true, a small calendar icon shows before the date.

**Example display:** _June 14, 2026 at 7:00 PM_

<!-- screenshot: Event Date block output with the calendar icon, date, and time -->

## Event Location

Displays the location string for the event.

- **`showIcon`** — when true, a location pin icon shows before the text.

**Example display:** _Riverside Hall, 120 Main St_

<!-- screenshot: Event Location block output with the pin icon and address text -->

## Event Price

Displays the event price. It has no attributes — it inherits your currency setting.

- A **paid event** shows the formatted price, e.g. **$50.00**.
- A **free event** (price set to 0) shows the word **"Free"**.
- The default currency symbol is `$`. Change this in the plugin settings.

**Example displays:** `$50.00` or `Free`

<!-- screenshot: Event Price block output showing $50.00 for a paid event -->

## Booking Trigger

Renders a button that opens the booking modal when clicked. Use this when you want a button instead of the full booking form visible immediately.

- **`text`** — the button label. Default is "**Book Now**".

**Example display:** a button labeled "Book Now"

<!-- screenshot: Booking Trigger block output showing a styled Book Now button -->

## Where to use these blocks

| Location | Works? |
|---|---|
| Single Event template | Yes — primary use |
| Query Loop / Nemtly Events block | Yes |
| Standalone page (not event context) | Limited — needs event context to display data |

These blocks pull from the current event in the loop or template. On a plain page with no event context, they may appear empty.

## Related

- [Add a booking form to a page](add-booking-form-to-page.md)
- [Event list block](event-list-block.md)
- [Shortcodes and page builders](shortcodes-and-page-builders.md)
