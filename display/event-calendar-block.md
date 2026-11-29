---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Event Calendar Block

_What this covers: how to add the interactive Event Calendar block, switch between views, and what your visitors experience._

<!-- screenshot: The Event Calendar block showing a month view with several events highlighted on different days -->

The **Event Calendar** block is an interactive calendar that lets visitors browse your events by date and click through to view details and book. It is the best choice when you have many events spread across dates and want visitors to explore visually.

## Add the Event Calendar block

1. Open any page or post in the **Block Editor**.
2. Click the **+** inserter.
3. Search for **Event Calendar**.
4. Click to add it to the page.
5. **Update** or **Publish** the page.

<!-- screenshot: The block inserter search results showing the Event Calendar block -->

The calendar appears on the frontend immediately, populated with your published events.

## Calendar views

Visitors can switch between four views using the controls at the top of the calendar:

| View | What it shows |
|---|---|
| **Month** | A full month grid with events marked on their days |
| **Week** | A seven-day column layout with timed event blocks |
| **Day** | A single day, hour-by-hour |
| **List** | A chronological list of upcoming events |

<!-- screenshot: The calendar toolbar with the Month / Week / Day / List view toggle buttons -->

Visitors click an event in any view to open its details page, where they can book.

## What visitors experience

- The calendar loads with the current month (or chosen view) by default.
- Events appear as labeled entries on their dates.
- Visitors navigate forward and backward with the **Prev / Next** arrows.
- Clicking an event takes the visitor to the single event page, where the booking form appears automatically.
- The calendar is responsive and works on mobile.

## Customization notes

- The calendar inherits your theme's fonts and the plugin's color tokens.
- All published, upcoming events appear automatically — you do not add events to the calendar one by one.
- To remove an event from the calendar, set it to draft or trash it in **Nemtly Booking → Events**.

## Use the calendar via shortcode

If you are using the Classic Editor or a page builder, use the shortcode instead:

`[nemtly_calendar]`

See **shortcodes-and-page-builders.md** for builder-specific instructions.

## Related

- [Event list block](event-list-block.md)
- [Shortcodes and page builders](shortcodes-and-page-builders.md)
- [Add a booking form to a page](add-booking-form-to-page.md)
