---
product: nemtly-booking
section: getting-started
audience: user
plugin_version: 2.6.0
---

# Installing Nemtly Booking

_What this covers: how to install and activate the plugin, what happens on activation, and how to confirm everything is working._

## Before You Start

Nemtly Booking is a free WordPress plugin for events, appointments, and bookings. It includes built-in Stripe payments and Google Calendar sync. Before installing, make sure your site meets the [minimum system requirements](system-requirements.md).

## Method 1: From Your WordPress Dashboard (Easiest)

This is the simplest method and works for most users.

1. Go to **Plugins → Add New** in your WordPress dashboard.
2. In the search box, type **Nemtly Booking**.
3. When the plugin appears in the results, click **Install Now**.
4. Wait for the install to finish, then click **Activate**.

<!-- screenshot: WordPress Plugins Add New screen showing Nemtly Booking in search results with the Install Now button -->

## Method 2: Manual Upload

Use this method if you downloaded the plugin as a zip file (for example, from a bundle or a direct download link).

1. Go to **Plugins → Add New** in your WordPress dashboard.
2. Click the **Upload Plugin** button at the top of the screen.
3. Choose the zip file you downloaded.
4. Click **Install Now**.
5. After the install completes, click **Activate**.

<!-- screenshot: Upload Plugin screen with the file chooser and Install Now button -->

## Method 3: WP-CLI (Advanced)

If you manage your site with WP-CLI, you can install and activate in one step:

`wp plugin install nemtly-booking --activate`

This is a convenience option for advanced users and command-line workflows. Most site owners will use Method 1 or 2.

## What Happens on Activation

When you activate Nemtly Booking, the plugin automatically:

- Creates its custom database tables for bookings, payments, and related data.
- Registers the **Events** custom post type, where you will create and manage your events.
- Registers event categories and event tags so you can organize your events.
- Adds the **Nemtly Booking** admin menu with submenus for **Events**, **Bookings**, **Payments**, and **Settings**.

You may also see a prompt to run the optional [setup wizard](setup-wizard.md). You can run it now or skip it and come back later.

## How to Verify the Installation Worked

1. Look at the left-hand admin menu. You should see **Nemtly Booking** listed with submenus **Events**, **Bookings**, **Payments**, and **Settings**.
2. Go to **Nemtly Booking → Events**. You should see an empty events list with an option to add your first event.

If the menu is there, the plugin is installed and active.

<!-- screenshot: WordPress admin sidebar showing the Nemtly Booking menu expanded with all submenus -->

## Troubleshooting

**I see a "Dependencies missing" admin notice.**

This notice appears only when the plugin was installed from source (for example, cloned from a repository) without its PHP dependencies. It does not affect users who install from the WordPress.org plugin directory. If you see it, the dependencies need to be re-installed; contact whoever set up your site or the developer who provided the plugin.

**The plugin menu does not appear after activation.**

Check that the plugin is activated on the **Plugins → Installed Plugins** screen. If it is listed but inactive, click **Activate**. If activation fails, confirm your site meets the [minimum requirements](system-requirements.md), especially the PHP version.

## Related

- [System Requirements](system-requirements.md)
- [Quick Start: Your First Booking](quick-start-first-booking.md)
- [Setup Wizard](setup-wizard.md)
