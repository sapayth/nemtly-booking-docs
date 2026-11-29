---
product: nemtly-booking
section: display
audience: user
plugin_version: 2.6.0
---

# Per-Event Styling

_What this covers: the Event Design card and Styling wizard step, how templates work, what each
control does, and where the styling shows up on your site._

<!-- screenshot: The Event Design card in the event editor, showing 6 template swatches,
     color/token controls on the left, and a live EventHero preview on the right -->

Every event has its own optional **Event Design** — a visual template plus customizable colors,
shapes, spacing, and typography that are applied when that event is displayed on the frontend.
This lets you give a specific event (a yoga class, a workshop, a consultation) its own branded
look without changing your whole site's theme.

## Where to find it

1. Go to **Nemtly Booking → Events**.
2. Create a new event or edit an existing one.
3. Scroll to the **Event Design** card (between Booking Settings and Categories).
   - In the setup wizard, this is the **Styling** step (step 5).

<!-- screenshot: The Event Design card in the main event form, between Booking Settings
     and Categories & Tags -->

## How it works: templates + customization

You start by picking a **template** — a pre-designed combination of colors, shapes, and type.
Then you can customize any individual setting on top of that template. You don't have to start
from scratch.

### Picking a template

Click any of the 6 template swatches at the top of the editor. The template fills in all design
settings instantly, and the live preview updates to show the result.

| Template | Look | Best for |
|----------|------|----------|
| **Mono** | Clean near-black on white (the default) | Any event — neutral and professional |
| **Bold** | High-contrast, hard borders, sharp corners | Bold brands, tech, startup events |
| **Warm** | Earthy cream and brown, soft serif headings | Yoga, wellness, therapy, studios |
| **Ocean** | Calm blue on white | Consultants, professional services |
| **Forest** | Natural green, rounded pill buttons | Education, outdoor, nature events |
| **Festive** | Vibrant amber, bold type, pill shapes | Parties, fitness, celebrations |

### Customizing

After picking a template (or instead of one), you can adjust any setting individually. Each
control shows **"Inherits theme default"** until you change it. Changed settings override the
template; unchanged settings stay as the template defined them.

Click **Clear all styling** to remove everything and go back to your theme's default look.

## What each control does

### Colors

| Control | What it changes | Default |
|---|---|---|
| **Accent color** | Buttons, links, and the event hero background | Inherits your theme's color |
| **Accent text color** | Text/icons on accent-colored surfaces (button labels) | Inherits your theme's color |
| **Surface color** | Background for cards and input fields | Inherits your theme's color |
| **Text color** | Headings and body text | Inherits your theme's color |
| **Border color** | Card and divider borders | Inherits your theme's color |
| **Muted text color** | Secondary/metadata text (dates, locations, spots) | Inherits your theme's color |

### Shape

| Control | What it changes | Options |
|---|---|---|
| **Card radius** | Corner roundness on cards and inputs | Sharp, Rounded, Pill |
| **Button radius** | Corner roundness on buttons (separate from cards) | Sharp, Rounded, Pill |
| **Shadow** | Card shadow/elevation depth | None, Low, Medium, High |

### Typography & Spacing

| Control | What it changes | Options |
|---|---|---|
| **Spacing** | Density of padding inside the hero card | Compact, Normal, Loose |
| **Heading size** | Font size of the event title | Small, Medium, Large |
| **Heading weight** | Font weight (thickness) of the event title | Normal, Medium, Semibold, Bold |
| **Heading font** | Typeface for headings — uses your theme's font by default | Inherit, Serif, Sans-serif |

The Serif and Sans-serif options use your browser's built-in system fonts — no web fonts are
loaded, so your site stays fast.

## The live preview

The right side of the editor shows a **live preview** of how the event's hero card will look.
This is the actual component your customers see — not a mockup — so what you see is exactly what
you get. It updates instantly as you change any setting.

The preview shows the hero entry card (title, date/time, location, price, and Book Now button).
When a customer clicks "Book now," the full booking wizard opens with the same styling applied.

## Where the styling appears

Per-event styling is applied automatically wherever that event is displayed:

- The event's own page, or any page using the **[`[nemtly_event id="..."]`](shortcodes-and-page-builders.md#single-event-widget-nemtly_event)**
  shortcode — the hero and the booking wizard pick up the event's design.
- The event's card in the **[`[nemtly_event_list]`](shortcodes-and-page-builders.md)** grid or
  list — each event can have its own look, independent of other events.
- The booking form for that event (`[nemtly_booking_form event_id="..."]`).

If you leave every field at its default and pick no template, the event displays exactly as it
did before — there is no visual change.

## Scope

Per-event styling applies to the **shortcode-rendered** event widget and event list described
above. Gutenberg blocks (Event Date, Event Location, Price, Booking Trigger, etc.) and Elementor
widgets have their own block/widget-level styling controls and are not affected by this setting.

## Related

- [Shortcodes and page builders](shortcodes-and-page-builders.md)
- [Add a booking form to a page](add-booking-form-to-page.md)
- [Event list block](event-list-block.md)
