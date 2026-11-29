---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Event List Block (Nemtly Events)

_What this covers: how to add the Nemtly Events block, what visitors see, and how it can be customized as a Query Loop variation._

<!-- screenshot: A grid of upcoming event cards with a search box and filter controls above them -->

The **Nemtly Events** block (also called the Event List) displays your upcoming events in a searchable, filterable list or grid with pagination. It is the best choice when you want visitors to browse and filter events rather than navigate a calendar.

## Add the Nemtly Events block

1. Open a page or post in the **Block Editor**.
2. Click the **+** inserter.
3. Search for **Nemtly Events**.
4. Click to add it to the page.
5. **Update** or **Publish**.

<!-- screenshot: The block inserter with "Nemtly Events" in the search results -->

The block populates automatically with your published, upcoming events.

## What visitors can do

- **Search** events by keyword.
- **Filter** by category or other available filters.
- **Browse** a grid or list of event cards.
- **Paginate** through results when there are many events.
- Click an event to view details and book.

<!-- screenshot: A visitor's view of the event grid with the search field populated and filter dropdowns expanded -->

## Grid vs. list layout

The block supports both a grid (card) layout and a list layout. Choose the look that fits your site. The grid works well for visual events with images; the list is cleaner for text-heavy schedules.

## Built on the Query Loop (for power users)

The Nemtly Events block is a **variation of the core WordPress Query Loop block**. This means:

- It works anywhere the Block Editor is available.
- It is highly customizable — you can modify the inner blocks (image, title, date, price, excerpt) just like a Query Loop.
- Advanced users can fine-tune the layout, typography, and spacing using the standard Block Editor controls.

You do not need to touch the Query Loop settings to use it — the defaults work out of the box. But if you want deeper control, the variation inherits all Query Loop customization powers.

## Use the event list via shortcode

If you are using the Classic Editor or a page builder, use the shortcode instead:

`[nemtly_event_list]`

See **shortcodes-and-page-builders.md** for details.

## Related

- [Event calendar block](event-calendar-block.md)
- [Shortcodes and page builders](shortcodes-and-page-builders.md)
- [Nemtly blocks reference](nemtly-blocks-reference.md)
