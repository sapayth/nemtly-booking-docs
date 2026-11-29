---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Elementor Widgets

_What this covers: the Event Calendar widget for Elementor — where to find it, what each setting does, and its default value._

<!-- screenshot: The Elementor editor panel showing the "Nemtly Booking" widget category expanded, with the Event Calendar listed -->

If you build pages with **Elementor**, you no longer need to paste a shortcode into a Shortcode widget. Nemtly Booking adds a native **Event Calendar** widget you can drag onto any page, configure visually, and preview with your real event data — right inside the Elementor editor.

> **Prefer shortcodes, or use a different builder?** See [Shortcodes and Page Builders](shortcodes-and-page-builders.md). The shortcodes still work everywhere, including inside Elementor.

## Requirements

- **Elementor** (free) must be installed and active. If Elementor is not active, this widget simply doesn't appear — nothing else in Nemtly changes.
- You need at least one **published** event.

## Finding the widget

In the Elementor editor, open the widget panel and look for the **Nemtly Booking** category. You'll find:

| Widget | What it places on the page |
|---|---|
| **Event Calendar** | An interactive calendar of your events (month / week / day / list views) |

<!-- screenshot: The Event Calendar widget in the Elementor panel -->

---

## Event Calendar

Places an interactive calendar that pulls in your events automatically. Visitors can switch views, filter, and book directly from the calendar. This is the same calendar as the Event Calendar block — see [Event Calendar](event-calendar-block.md) for a deeper tour of how it behaves for visitors.

### Settings

| Setting | What it does | Default |
|---|---|---|
| **Default view** | The view shown when the calendar first loads: Month, Week, Day, or List. | Month |
| **Available views** | Which view buttons visitors can switch between. | Month, Week, Day, List |
| **Show toolbar** | Shows the top toolbar (Today button, prev/next, view switcher). | On |
| **Show filters** | Shows the category / tag filter controls. | On |
| **Filter by categories** | Limit the calendar to specific event categories. Leave empty for all. | All |
| **Filter by tags** | Limit the calendar to specific event tags. Leave empty for all. | All |
| **Event type** | Limit to a single event type (one-on-one, group, event) or show all. | All |
| **First day of week** | Which weekday the calendar starts on. | Sunday |
| **Events per cell** | How many events to show in a day cell before "+N more". | 3 |
| **Show booking button** | Shows a "Book Now" action on each event in the calendar. | On |
| **Show past events** | Include events whose date has already passed. | Off |
| **Height** | Fixed calendar height or auto-fit to content. | Auto |

<!-- screenshot: Event Calendar widget settings with the view and filter controls -->

---

## What you see while editing

The **Event Calendar** widget renders a **live, interactive preview** right inside the Elementor editor — the real calendar with your actual events (and working view switching). When you change a widget's settings, the preview refreshes to match.

## Notes and edge cases

- **Deleted or unpublished event:** If an event that appears in the calendar is later unpublished or deleted, it will no longer show on the live page.
- **Multiple widgets on one page:** You can place as many Event Calendar widgets as you like on a single page. They share assets efficiently and won't slow the page down by loading anything twice.

## Related

- [Shortcodes and Page Builders](shortcodes-and-page-builders.md) — the shortcode equivalents, and Divi / Beaver Builder / Classic Editor usage
- [Event Calendar](event-calendar-block.md) — full visitor-facing tour of the calendar
- [Add a Booking Form to a Page](add-booking-form-to-page.md) — the block-editor and shortcode ways to place a form
