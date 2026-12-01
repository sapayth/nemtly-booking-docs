---
product: nemtly-booking
section: staff
audience: user
plugin_version: 2.7.0
---

# Team Panel for Staff and Managers

_What this covers: the page where your staff and managers run bookings without ever seeing the WordPress admin, and what each role can do there._

## What it does

The Team panel is a page on your site where your team signs in and works. Staff see and manage their own bookings and hours. A manager can run the whole business day to day: all bookings, staff, events and payments. Neither can change your plugin settings or the rest of your WordPress site.

## Roles

| Role | Who it's for |
|---|---|
| **Staff** | People who take bookings, such as instructors, therapists and stylists |
| **Manager** | Someone who runs the bookings for you, such as a studio or store manager |

You (the site administrator) keep full access in the WordPress admin.

## What each role can do

| | Staff | Manager |
|---|---|---|
| See bookings | Their own | Everyone's |
| Confirm, cancel and reschedule bookings | Their own | Everyone's |
| Edit working hours and time off | Their own | Everyone's |
| Connect their own Google Calendar | Yes | Yes |
| Add and remove staff, assign staff to events | No | Yes |
| Create and edit events | No | Yes |
| See payments, record balances paid at the venue, refund | No | Yes |
| Change plugin settings, coupons, tax and invoice settings | No | No |

## Setting it up

1. Go to **Nemtly Booking → Settings → Pages**. Under **Team panel page**, Nemtly has created a page called **Team**. You can pick another page instead; add the **Team Panel** block or the `[nemtly_team_panel]` shortcode to it.
2. Give people a role:
   - **Staff:** as today, under **Users → Edit user → Nemtly staff**. A manager can also add staff from the panel.
   - **Manager:** under **Users → Edit user**, choose **Nemtly manager** as the role.
3. Send your team the link to the Team page.

<!-- screenshot: Settings → Pages with the Team panel page chosen -->

## Signing in

Your team signs in on the Team page with their WordPress username (or email) and password. If they open the WordPress admin, they're sent to the Team page instead, and the WordPress toolbar is hidden for them. Someone who also writes posts on your site (an Author or Editor) keeps the WordPress admin as well.

To reset a password, they use **Lost your password?** on the sign-in form.

<!-- screenshot: Team panel sign-in form -->

## Inside the panel

The Team panel fills the whole screen with its own menu. Your theme's header and footer don't appear on it. Everything works on a phone.

### Menu

| Screen | Staff | Manager |
|---|---|---|
| Today | Yes | Yes |
| Bookings | Yes | Yes |
| Hours | Their own | Anyone's |
| Staff | No | Yes |
| Events | No | Yes |
| Payments | No | Yes |
| Account (Google Calendar, sign out) | Yes | Yes |

On a phone the menu is a bar along the bottom of the screen. Staff see **Today**, **Bookings**, **Hours** and **Account**. Managers see **Today**, **Bookings**, **Staff**, **Events** and **More**, which opens **Payments**, **Hours** and **Account**. On a larger screen the whole menu is down the left side.

<!-- screenshot: Team panel menu on a phone and on a laptop -->

### Today

This is the first thing your team sees. Managers can choose one staff member or **Everyone** at the top.

- **Needs action:** bookings waiting to be confirmed and balances still due. Tap one to open it.
- **Today:** today's sessions in time order, with the customer, the event and its status. Online sessions have a **Join** button. Managers also see who's taking each session.
- **Next 7 days:** the same, grouped by day.

If nothing's booked, the panel says so instead.

<!-- screenshot: Team panel Today view on a phone -->

### Bookings

A list of bookings, or a calendar of them. Search by customer name or email, and filter by status. Managers can also filter by staff member and event. Staff see only their own bookings.

Open a booking to see the customer's details and answers, the time, the price and what's been paid. From there you can:

- **Confirm** a booking that's waiting, or **Cancel** it
- **Reschedule** it to another free time
- **Join meeting** for an online session
- **Download invoice**
- **Record payment** for a balance paid at the venue (managers; see [Deposits](../payments/deposits.md))

Bookings can't be deleted from the panel, only cancelled. Deleting stays in **Nemtly Booking → Bookings** for the site administrator.

<!-- screenshot: Team panel booking details -->

### Hours

Weekly working hours and time off. Staff edit their own. Managers choose a staff member first.

- **Working hours:** the days and times you work. Customers can only book you inside them.
- **Time off:** dates you're away, such as a holiday or a sick day. Add a start date, an end date and a note if you like. You can't be booked on those dates. Bookings already made for those dates stay as they are, so the panel warns you if there are any.

<!-- screenshot: Team panel Hours screen with a time off entry -->

### Staff (managers only)

Everyone on the team, with their events. Tap **Add staff** and enter a name and email: they're emailed a link to set their password. Open someone to change their hours and time off, choose which events they work on, or **Remove from team**. Removing someone doesn't delete their WordPress account or their past bookings. If they still have bookings coming up, the panel says how many, and you need to move those to someone else first.

Managers can't change administrators, and can't add anyone as anything other than staff.

### Events (managers only)

Your events. Tap one to edit it, or **New event** to create one, with the same editor you use in the admin.

### Payments (managers only)

Payments, with the same filters as **Nemtly Booking → Payments**. Open a payment to see its booking, or **Refund** it: all of it, or an amount you choose. Refunds go back through Stripe. Payments taken at the venue can't be refunded here; give that money back yourself.

### Account

Your name, **Sign out**, and your Google Calendar.

Click **Connect Google Calendar** to:

- get your bookings added to your own Google Calendar (they still go to the site's calendar too)
- have your Google busy times block your slots (see [Block Busy Times](../integrations/google-busy-times.md))
- have Google Meet links for your sessions created in your account (see [Google Meet Links](../integrations/google-meet-links.md))

Google must first be set up by the site administrator under **Settings → Integrations**. Until then, this section doesn't appear.

### When something goes wrong

- **Not signed in:** the Team page shows the sign-in form.
- **Signed in without a team role:** the page says your account doesn't have access and suggests asking the site administrator.
- **Can't reach the site:** a message with **Try again**. Nothing you were typing is lost.
