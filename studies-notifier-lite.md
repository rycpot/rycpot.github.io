# Prolific Studies Notifier - Lite privacy policy

_Last updated: November 18, 2026_

Prolific Studies Notifier - Lite watches your Prolific studies page and shows a notification when a new study appears. This policy covers what it handles and where that goes.

**In short:** the developer runs no server, collects no analytics and can't see your data. Nothing is sold or shared. Your data leaves your browser only if you switch on cloud sync or a notification sound, and then only to the address you set.

## What it reads

- **Your Prolific studies list.** On app.prolific.com only, the extension reads the studies shown on the page: each study's id, title, researcher, reward, reward per hour, completion time and places left. It doesn't read anything else on Prolific or on any other site, and it doesn't read your Prolific account details, messages or submissions.

## What stays on your device

These are kept in Chrome's extension storage:

- **Seen-study history:** the studies above, with when each was first and last seen, for 30 days. Older ones are dropped.
- **Counter and chart data:** how many studies arrived each day, worked out from that history.
- **Notification state:** which studies were already notified about, and what the open notification shows.
- **Activity log** (on by default, can be switched off and cleared): why each study did or didn't notify, and cloud sync results.
- **Recent searches** and the chart view you picked.

**Settings** (refresh rate, notification and sound toggles, re-notify options, notify keywords, pinned searches, the cloud sync address and the sound link) are kept in Chrome's sync storage. If you've turned on Chrome sync, Chrome carries them to your other signed-in browsers, as it does for all extension settings. The developer can't see them.

## What is sent, and only when you switch it on

| Feature | Sent to | What is sent |
|---|---|---|
| Cloud sync (off until you paste in a URL) | Only the URL you enter, such as your own Firebase Realtime Database | Your seen-study history (the study details above, with first and last seen times), read and written at that address on the schedule you pick or when you press sync. If backups are on, the previous copy is saved next to it at the same address. Anyone holding that URL can read what's stored there, so keep it private. |
| Notification sound (off by default) | The site hosting the sound file: JukeHost (audio.jukehost.co.uk) for the default sound, or the link you set | A normal request to play the file. Nothing about you or your studies is sent. |

These services have their own privacy policies. The extension sends nothing else to them, and nothing at all to anyone else.

## Permissions

- **storage:** to keep the history, settings and counter described above.
- **notifications:** to show new-study notifications.
- **alarms:** to run cloud sync on a schedule.
- **offscreen:** to play the notification sound.
- **Prolific site access** (app.prolific.com): to read the studies list and open a study when you click it.
- **Firebase site access** (firebaseio.com and firebasedatabase.app): only for cloud sync, if you set a Firebase URL.

## What it does not do

- It doesn't sell, rent or share your data.
- It doesn't track your browsing, keep a browsing history or build a profile of you.
- It doesn't use your data for advertising or credit decisions, or for anything other than the features described above.
- It doesn't load or run code from the internet.

## Your control

- Notifications, the sound, cloud sync and the activity log can each be switched off in settings.
- You can export your study history to a file, and clear the activity log.
- Removing the extension deletes everything it stored in your browser. Data you synced to your own cloud address stays there until you delete it.

## Changes

If this policy changes, the new version will be published here with a new date.

## Contact

Questions about this policy: contact the developer through the extension's Chrome Web Store listing.
