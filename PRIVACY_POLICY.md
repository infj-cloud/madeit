# MadeIt Privacy Policy

Last updated: 23 December 2026

MadeIt tells people you chose that you arrived somewhere, and reminds you of errands at the right place. It does this without tracking you. This policy says what stays on your phone, what leaves it, and who receives it.

**In short**

- There is no live location tracking and no location history. Nobody can see where you are, including us.
- Your saved places stay on your phone.
- Places you attach to a *shared* errand are end-to-end encrypted. Our server stores them but can't read them.
- Activity is kept for 7 days.
- You don't need an email or password. You can add an email if you want to be able to recover your account.
- There are no ads and no analytics, and we don't sell data.

## What stays on your phone

- **Your saved places.** When you save Home, Work or any other place, its coordinates are stored on your phone and given to your phone's own geofencing system. That system tells MadeIt only that you *entered* a saved place. MadeIt doesn't record where you are in between. On Android, it also checks about every 15 minutes whether Location is switched on, so detection can restart by itself. That check doesn't read your position.
- **Your location while choosing a place.** "Use current location" reads your position once, to save that spot.
- **Your personal errands,** unless you choose to share one with your circle.
- **Your circle's encryption key,** in your phone's secure storage. It is never sent to us.

MadeIt turns off Android's cloud backup for its data, so your saved places aren't copied to Google Drive. The trade-off is that they're gone if you uninstall the app or change phones.

## What our server stores

If the app is connected to our server, it creates an **anonymous account**: a random ID, with no email, phone number or password. The server then stores:

| What | Why | How long |
| --- | --- | --- |
| Your random ID, and the display name you type | So your circle knows who arrived | Until you ask us to delete it |
| Your email, **only if you choose to link one** | Solely to recover your account and Pro after a reinstall or on a new phone. We don't send marketing, and your circle never sees it | Until you ask us to delete it |
| Your push notification token | To deliver pings to your phone | Until it stops working, or you ask us to delete it |
| Who is in your circle, and whether you've paused pings | To send pings to the right people | Until you leave the circle; the pause setting stays with your account |
| Activity shared with your circle, such as "Alex arrived at Home" or "Sam finished an errand", with the time | To show and send pings | Hidden from everyone after 7 days, then deleted by the next clean-up |
| Shared errands: the text, the place's **name**, its category and the reminder distance | So your circle can see and do them | Until someone deletes the errand, or the circle ends |
| A shared errand's **coordinates**, end-to-end encrypted | So your circle's phones can remind them there | Erased when the errand is marked done |
| If you buy Pro: a subscription number, its status and end date | To know whether Pro is on | Until you ask us to delete it |

Please note what is *not* encrypted end to end: display names, place names ("Home", "Boots") and errand text. They're encrypted in transit, and only your circle can read them through the app, but the server handles them in readable form. Don't put anything in them that you'd want kept from us.

Coordinates are different. They're encrypted on your phone with a key that only your circle's phones hold, so we can't read them even if we're asked to.

## Who else receives data

- **Supabase** hosts our server and database, and handles the technical data any host sees, such as IP addresses.
- **Expo** and **Google Firebase Cloud Messaging** deliver notifications. They process your push token and the notification's text, such as "Alex arrived at Home".
- **Photon (Komoot)** answers place searches. It receives the words you type and, to rank nearby results, the rough map area rounded to about 10 km. It isn't sent your exact position.
- **CARTO, OpenStreetMap and OpenStreetMap France** supply the pictures for the map you use to choose a place. They receive your IP address and which area of the map you're looking at.
- **Our email delivery provider** receives your address and the one-time code, if you link an email or restore an account.
- **Lemon Squeezy** handles payment if you buy Pro. It collects your email and payment details under its own privacy policy. We pass it only your random ID, not the email you linked. We never see your card details.

We don't give data to anyone else unless the law requires it. If it does, we can only hand over what's in the table above. That does not include readable locations or a location history, because we don't have them.

## Permissions MadeIt asks for

- **Location, including "Always":** so arrivals register while the app is closed. Used only to check whether you entered a saved place.
- **Notifications:** to show pings and reminders.

You can refuse or withdraw either one in your phone's settings.

## Your choices

- **Pause all pings** in the Circle tab stops detection and sharing at once.
- **Clear all** in the Activity tab deletes your activity from your phone, and the events you shared from the server.
- **Leave circle** removes you from it. When the last person leaves, the circle and its errands are deleted.
- **Uninstalling** deletes everything on your phone.
- **Restoring an account** on a phone deletes the temporary anonymous account that phone had, unless Pro was bought with it.
- **To see or delete what the server holds about you,** write to us from the email you linked. If you haven't linked one, send the anonymous ID shown at the bottom of the Circle tab before you uninstall: without it, we can't tell which account is yours.

Depending on where you live, you may have further legal rights over your data, including complaining to your data protection authority.

## Children

MadeIt isn't directed at children under 13, and we don't knowingly collect their data.

## Changes

If this policy changes, we'll update this page and the date at the top.

## Contact

madeit.app.team@gmail.com
