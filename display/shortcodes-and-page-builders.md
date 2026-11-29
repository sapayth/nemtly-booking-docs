---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Shortcodes and Page Builders

_What this covers: the full list of Nemtly Booking shortcodes with examples, and how to use them in Elementor, Divi, Beaver Builder, the Classic Editor, and the Block Editor._

<!-- screenshot: A shortcode pasted into the Elementor Shortcode widget, with the rendered calendar showing on the preview -->

Not using the Block Editor? Shortcodes are the answer. Nemtly Booking provides shortcodes for every major display feature, and they work in any builder that supports shortcodes — including **Elementor**, **Divi**, **Beaver Builder**, and the Classic Editor.

## Available shortcodes

| Shortcode | What it does |
|---|---|
| `[nemtly_calendar]` | Interactive event calendar (month/week/day/list views) |
| `[nemtly_event_list]` | Searchable, filterable event grid with pagination |
| `[nemtly_booking_form event_id="123"]` | Booking form for a specific event (replace `123` with the event ID) |
| `[nemtly_event id="123"]` | The full event widget — themed hero plus the inline booking wizard — for a specific event (replace `123` with the event ID) |
| `[nemtly_booking_dashboard]` | Customer self-service dashboard (magic-link login); place on a dedicated "My Bookings" page |

## Examples

**Event calendar on a "What's On" page:**

`[nemtly_calendar]`

**Upcoming events grid on your homepage:**

`[nemtly_event_list]`

**Booking form for event ID 42:**

`[nemtly_booking_form event_id="42"]`

**Full event widget for event ID 42:**

`[nemtly_event id="42"]`

**Customer dashboard on a "My Bookings" page:**

`[nemtly_booking_dashboard]`

## How to find the Event ID

1. Go to **Nemtly Booking → Events**.
2. Hover over an event in the list, or open it.
3. The **ID** is shown in the admin — use that number as the `event_id` value.

<!-- screenshot: The Events admin list with the event ID highlighted on hover -->

## Booking form behavior

The `[nemtly_booking_form]` shortcode is smart about context:

- It loads only for **published, upcoming events**.
- If the event is **fully booked**, it shows a waitlist option (group/event types) or a "Fully Booked" message.
- If the **booking window** isn't open or the cutoff has passed, an appropriate message shows.
- It auto-detects availability and only shows bookable slots.

## Single event widget (`[nemtly_event]`)

`[nemtly_event id="123"]` renders the complete event widget — the themed event hero followed
by the inline booking wizard — for one event. It's the easiest way to give an event its own
page or to embed a fully-styled event somewhere in your site.

The hero is server-rendered as real HTML, so the event's title, date, location, and price
appear instantly (no loading screen) and are visible to search engines. A JSON-LD `Event`
schema is emitted automatically for rich results. Clicking **Book now** replaces the hero in
place with the booking wizard.

If the event is **full** and the organizer has enabled waitlisting for it, the widget shows a
**Join waitlist** form instead of a "fully booked" message. Joiners receive a confirmation
email and are contacted automatically if a spot opens up.

If a per-event **Styling** has been set for the event (see [Per-event styling](per-event-styling.md)),
this widget — and the event's card in `[nemtly_event_list]` — automatically picks up those
colors and corner radius. Leave styling unset to inherit your theme's current look.

To grab the shortcode for a specific event without typing the ID by hand: open the event in
**Nemtly Booking → Events**, go to the **Styling** step, and use the **Copy** button next to
the `[nemtly_event id=...]` shortcode shown there.

## Use shortcodes in the Block Editor

1. Add a **Shortcode** block (or paste into any paragraph).
2. Type or paste the bracketed shortcode.
3. **Update** the page.

The shortcode renders on the frontend, not in the editor.

## Use shortcodes in Elementor

> **Prefer a native widget?** Nemtly Booking ships a dedicated Elementor Event Calendar widget that you configure visually — no shortcode needed. See [Elementor Widgets](elementor-widgets.md). The shortcode approach below still works if you'd rather use it.

1. Edit the page with **Elementor**.
2. Search for the **Shortcode** widget and drag it into place.
3. Paste the shortcode into the widget field.
4. **Update / Publish**.

<!-- screenshot: Elementor widget panel with the Shortcode widget selected, and the widget input field containing [nemtly_calendar] -->

## Use shortcodes in Divi

1. Edit the page with the **Divi Builder**.
2. Add a **Code** module (or **Text** module).
3. Paste the shortcode into the module content.
4. **Save** the module and update the page.

## Use shortcodes in Beaver Builder

1. Open the page in **Beaver Builder**.
2. Add a **HTML** module (or **Text Editor** module).
3. Paste the shortcode.
4. **Publish** the page.

## Use shortcodes in the Classic Editor

Paste the shortcode directly into the Visual or Text editor where you want it to appear, then **Update** the page.

## Related

- [Add a booking form to a page](add-booking-form-to-page.md)
- [Event calendar block](event-calendar-block.md)
- [Event list block](event-list-block.md)
- [Per-event styling](per-event-styling.md)
- [Nemtly blocks reference](nemtly-blocks-reference.md)
