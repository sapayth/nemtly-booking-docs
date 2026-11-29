---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Add a Booking Form to a Page

_What this covers: how to place a booking form on your site — automatically on the single event page, as a button, or embedded manually on any page._

<!-- screenshot: A published page showing the booking form with its default fields (Full Name, Email, Phone, Notes) and a Book button -->

## When the form appears automatically

You do not need to do anything for a booking form to appear on a single event's page. When you publish an event, the **single event template** displays the booking form automatically for any published, upcoming event. Most site owners never need to embed a form manually.

The automatic form is smart about context:

- It loads only for **published, upcoming events**.
- If an event is **fully booked**, it shows a waitlist option (for group and event types) or a "Fully Booked" message.
- If the **booking window isn't open** yet, or the cutoff has passed, an appropriate message shows instead of the form.
- It auto-detects availability and only shows bookable slots.

### Default form fields

The form includes these fields by default:

| Field | Required |
|---|---|
| Full Name | Yes |
| Email | Yes |
| Phone | No |
| Notes / Message | No |

## Add a "Book Now" button with the Booking Trigger block

Sometimes you do not want the full form visible immediately. The **Booking Trigger** block renders a button (default text "**Book Now**") that opens the booking modal when a visitor clicks it.

To add it:

1. Open the page or event in the **Block Editor**.
2. Click the **+** inserter and search for **Booking Trigger**.
3. Add the block where you want the button.
4. (Optional) Change the button text in the block settings — the default is "Book Now".

<!-- screenshot: The Booking Trigger block in the editor with the "Book Now" button, and the block settings sidebar showing the text field -->

## Embed a booking form on any page (shortcode)

To place a specific event's booking form on any page, post, or builder section, use the shortcode:

`[nemtly_booking_form event_id="123"]`

Replace `123` with the real event ID.

### How to find the Event ID

1. Go to **Nemtly Booking → Events**.
2. Hover over an event in the list (or open it to edit).
3. The **ID** is shown in the admin — note the number.
4. Use that number as the `event_id` value in the shortcode.

<!-- screenshot: The Events admin list with the event ID highlighted on hover -->

In the **Block Editor**, paste the shortcode into a **Shortcode** block or directly into a paragraph. In page builders like Elementor or Divi, use a Shortcode widget. See **shortcodes-and-page-builders.md** for builder-specific steps.

## Manual embedding vs. automatic

| Scenario | Use |
|---|---|
| Single event page | Automatic — nothing to do |
| Landing page promoting one event | `[nemtly_booking_form event_id="X"]` |
| Anywhere you want a button instead of the full form | **Booking Trigger** block |
| Page builder (Elementor, Divi, etc.) | Shortcode inside a Shortcode widget |

## Related

- [Booking Trigger reference](nemtly-blocks-reference.md)
- [Shortcodes and page builders](shortcodes-and-page-builders.md)
- [Event list block](event-list-block.md)
