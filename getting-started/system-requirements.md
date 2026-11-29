---
product: nemtly-booking
section: getting-started
audience: user
plugin_version: 2.6.0
---

# System Requirements

_What this covers: the minimum and recommended server setup for Nemtly Booking, which PHP extensions are required, and how to check your versions._

## Minimum and Recommended Requirements

Nemtly Booking runs on most standard WordPress hosting. The table below shows the minimum versions required to run the plugin, along with recommended versions for best performance and compatibility.

| Component | Minimum | Recommended |
|---|---|---|
| PHP | 7.4 | 8.1 or higher |
| WordPress | 5.8 | 6.4 or higher |
| MySQL | 5.7 | 8.0 or higher |
| MariaDB | 10.2 | 10.6 or higher |

A modern PHP version (8.1+) is recommended for security, speed, and long-term compatibility with WordPress itself.

## Required PHP Extensions

Nemtly Booking relies on the following PHP extensions. Most hosting providers include these by default.

| Extension | Why It Is Needed |
|---|---|
| `curl` | Handles external requests such as Stripe payment API calls |
| `json` | Encodes and decodes data used throughout the plugin |
| `mbstring` | Supports multibyte characters in event names and customer details |
| `openssl` | Provides secure encryption for sensitive data and API communication |

If any of these are missing, the plugin may not function correctly. In most cases you do not need to do anything, as quality hosts enable them automatically.

## How to Check Your Versions

You can view your environment details directly from WordPress without any extra tools.

1. Go to **Tools → Site Health** in your WordPress dashboard.
2. Click the **Info** tab.
3. Look at the **Server** section for your PHP version and database version.
4. Check that the versions meet or exceed the minimums in the table above.

<!-- screenshot: Tools Site Health Info tab showing the Server section with PHP and database versions -->

## What to Do If Your Site Does Not Meet the Requirements

If your PHP version is too low or a required extension is missing, contact your hosting provider. Most hosts offer a way to upgrade PHP from their control panel, and support staff can usually enable any missing extensions for you. Upgrading PHP is free and typically takes only a few minutes.

If you manage your own server, switch to PHP 8.1+ and ensure the `curl`, `json`, `mbstring`, and `openssl` extensions are installed and enabled.

## wp-config.php Constants

Nemtly Booking does not require any special constants or settings in your `wp-config.php` file. It works with a standard WordPress installation. You do not need to edit any configuration files.

## Related

- [Installation](installation.md)
- [Setup Wizard](setup-wizard.md)
- [Quick Start: Your First Booking](quick-start-first-booking.md)
