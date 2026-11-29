---
product: nemtly-booking
section: notifications
audience: user
plugin_version: 2.6.0
---

# Customize Email Templates

_What this covers: how to personalize the subject lines and message bodies of every email Nemtly Booking sends._

## Where to find the settings

All email templates live in one place: **Nemtly Booking → Settings → Emails**. From there you can edit the confirmation email, the admin notification, and reminder emails separately.

<!-- screenshot: Emails settings screen listing each editable email type -->

## What you can customize

For each email type you can edit two fields:

| Field | What it controls |
|---|---|
| **Subject** | The email's subject line |
| **Message** | The body of the email |

You can write different content for each of the three email types, so your confirmation message can sound different from your reminder, and your admin notification can include whatever internal details you need.

<!-- screenshot: Subject and message editor for the confirmation email -->

## Using dynamic fields (placeholder tokens)

You do not have to hard-code customer details into your emails. Nemtly supports placeholder tokens that get replaced with real data when the email is sent. You can insert fields like:

- The attendee's name
- The event title
- The event date and time
- The location

Inserting these tokens lets each email fill in the correct details automatically — one confirmation email template serves every event and every customer. The exact token syntax is configured in the email editor UI, where you pick the field you want and it is placed into your message.

<!-- screenshot: Token picker or insert-field control inside the message editor -->

**Tip:** Always include the event title and date/time in both the subject and the message. It helps customers recognize the email instantly and reduces support questions.

## HTML formatting

Emails are HTML-formatted, which means you can use line breaks, bold text, lists, and links to make messages readable and on-brand. Keep formatting simple and avoid pasting in complex markup from other sources — clean, well-spaced text renders most reliably across email clients.

<!-- screenshot: A formatted email preview showing clean HTML layout -->

## What is not available

Nemtly does not support advanced email automation such as:

- Birthday-triggered emails
- Multi-step follow-up sequences
- Custom event-based triggers

The three built-in email types (confirmation, admin notification, reminder) cover the essentials.

## Related

- [Confirmation and Reminder Emails](confirmation-and-reminder-emails.md)
- [Google Calendar Sync](../integrations/google-calendar-sync.md)
