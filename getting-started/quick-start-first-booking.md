---
product: nemtly-booking
section: getting-started
audience: user
plugin_version: 2.6.0
---

# Quick Start: Your First Booking

_What this covers: a step-by-step walkthrough to go from a fresh install to a working booking page in about ten minutes._

This guide walks through the happy path, the fastest route to seeing Nemtly Booking in action. Once you complete it, you will have a published event and a page where your visitors can book it.

## Prerequisites

Before you start, make sure the plugin is installed and activated. If you have not done that yet, follow the [installation guide](installation.md).

## Step 1: Run the Setup Wizard (Optional)

When you activate Nemtly Booking for the first time, you may see a prompt to run the [setup wizard](setup-wizard.md). The wizard helps you set your timezone, event defaults, and notification preferences in a couple of minutes.

You can run the wizard now or skip it. Anything it configures can be changed later in **Nemtly Booking → Settings**. Either way, you can proceed with the next steps.

<!-- screenshot: First-activation prompt offering to start the setup wizard or skip it -->

## Step 2: Connect Stripe (Optional, for Paid Events)

If you plan to charge for bookings, connect Stripe so you can accept payments.

1. Go to **Nemtly Booking → Settings → Payments**.
2. Follow the prompts to connect your Stripe account.

Stripe supports credit and debit cards, Apple Pay, and Google Pay. If your event is free (price set to zero), payment is skipped entirely and you do not need Stripe.

You can skip this step for now and connect Stripe later. Offline or manual payment is also available if you prefer to handle payment outside the plugin.

<!-- screenshot: Settings Payments screen with the Stripe connect button -->

## Step 3: Create Your First Event

1. Go to **Nemtly Booking → Events → Add New**.
2. The event editor opens as a four-step form:
   - **Basic Info:** name, description, and event type.
   - **Schedule:** date, time, and availability.
   - **Booking & Pricing:** capacity, price, and booking options.
   - **Advanced:** additional settings.

Choose the event type that fits what you offer. The three types are:

| Event Type | Best For |
|---|---|
| One-on-One | Appointments with a single person |
| Group | Classes and workshops with a set capacity |
| Event | A single date-based gathering |

Fill in the details for each step. For a full explanation of event types and their options, see the [event types guide](../events/event-types-explained.md).

<!-- screenshot: Event editor showing the four-step form with Basic Info step active -->

## Step 4: Publish Your Event

Once you have filled in the details, click **Publish**. Your event is now live and ready to accept bookings, but visitors need a way to find it. That is the next step.

<!-- screenshot: Event editor with the Publish button highlighted -->

## Step 5: Add a Calendar or Event List to a Page

Now place a booking display on a page your visitors will see. You have two options.

**Using a Gutenberg block (recommended):**

1. Go to **Pages → Add New** (or edit an existing page).
2. Add a new block and search for **Event Calendar** or **Nemtly Events**.
3. Insert the block and save or publish the page.

<!-- screenshot: Block editor inserting the Event Calendar block -->

**Using a shortcode:**

You can also paste any of these shortcodes into a page or post:

- `[nemtly_calendar]` displays the event calendar.
- `[nemtly_event_list]` displays a list of your events.
- `[nemtly_booking_form event_id="X"]` shows a booking form for a specific event. Replace `X` with the event ID.
- `[nemtly_booking_dashboard]` shows a customer dashboard where returning customers can view their bookings via a magic-link login (no password or account needed).

## Step 6: Test the Booking Flow

Open the page you just created in a new browser tab or an incognito window. Try booking your event end to end, including the payment step if you connected Stripe. This confirms everything is working before you share the page with real customers.

<!-- screenshot: Frontend booking page showing a calendar with an available event -->

## You Are Done

If the test booking went through, your setup is complete. From here you can:

- Add more events from **Nemtly Booking → Events**.
- Review incoming bookings from **Nemtly Booking → Bookings**.
- Check payment records from **Nemtly Booking → Payments**.
- Fine-tune options in **Nemtly Booking → Settings**.

## Related

- [Installation](installation.md)
- [Setup Wizard](setup-wizard.md)
- [Event Types Explained](../events/event-types-explained.md)
