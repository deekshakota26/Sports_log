# Sports Log

A personal, phone-only multi-sport fitness tracker. The whole app is one self-contained file, `index.html`, built for an Android phone. There is no server and no account.

## Where the data lives

- Everything you log is stored in the browser's `localStorage` (key `gymlog.v1`) on the device. Nothing is sent anywhere.
- This repository holds only the app code. Your logged data is never in it. Any numbers or names shown in this README are examples, and `.gitignore` keeps backup and data files out.
- Because the data is in one browser, clearing site data or switching browser or phone loses it. Use **Week → Backup** now and then.

## Tabs

| Tab | What it does |
|---|---|
| **Week** | Your routine for the week. Tap Log on a session to open it. Also holds the backup tools. |
| **Calendar** | Month and week views with DONE and PLAN chips per sport, mood emoji, and period shading. Tap a day to open or log a session. The Period card (start and end) is under the calendar. |
| **Plan** | Choose a focus for each gym and flexibility day, swap exercises, edit warm-up and stretch lists, save and reuse four-week blocks, browse and extend the exercise catalog. Also has the Period card and the swimming plan. |
| **Today** | Log a session: sets, reps, weights or hold seconds, warm-up and stretch checklists, how it felt, mood, a note, and an Add to Google Calendar link. Shows "Period day N" when relevant. |
| **Progress** | A chart per exercise over time, with period weeks shaded. |

## Example week

The Week tab lists sessions per day. This is an example layout, not a real schedule. You edit the routine to match your own.

| Day | Example sessions |
|---|---|
| Mon | Sport A, Sport B |
| Tue | Calisthenics |
| Wed | Sport A |
| Thu | Upper body |
| Fri | Lower body |
| Sat | Flexibility (morning), Sport C |
| Sun | Flexibility (morning), Swimming |

## Sports

- **Gym.** Upper body (back, chest, biceps, shoulders, triceps), lower body (quads, glutes, hamstrings, calves) and calisthenics (handstand, L-sit, push-ups, pull-ups, crow). Each exercise has sets x reps, a weight where it applies, and a short how-to. The "Last time" line shows your previous entry.
- **Flexibility.** Four targets: front splits, middle splits, pancake and backbend. Each has starter exercises logged as hold seconds per set. An optional gap-to-the-floor measurement in cm is charted under Progress. The starter exercises are suggestions to edit.
- **Swimming.** A drill list with targets in lengths or reps, plus a best-effort field.
- **Pole dance.** Technique sessions with a level, and heels sessions without one.
- **Badminton.** A skill list rated 1 to 5.
- **Boxing.** English boxing: a catalog of moves and combinations, each rated 1 to 5, with sparring notes. The catalog persists and you can add to it.

Every session also records how it felt, a mood emoji and a note. A "Did not happen" checkbox marks a planned session as skipped, with an optional reason, and the calendar shows it struck through.

## Period tracking

Log "Period started" and "Period ended" on Calendar or Plan. It shades the calendar and the Progress charts, and Today shows the day number. It is private and stays on the device.

## Backup and restore

Under **Week → Backup** (the app also downloads a dated backup by itself when you open it and a week has passed since the last one): Download backup file (named like `sports-log-backup-29-11-2026.json`), Show as text, Copy, Email backup, and Restore from a file or pasted text. The email button opens your mail app and copies the backup to the clipboard, so paste it into the message. It cannot attach a file, and sending it puts a copy in your email account.

## Data versions

The stored data has a library version (`libv`, currently 6). Opening the app upgrades older data automatically and keeps your own exercises, plans and logs.

## Running and updating

Open `index.html` in a browser. To use it as an app on Android, add the page to the home screen from the browser menu. Keep the same address so your data stays with it, since `localStorage` is tied to the page's origin.

## Google Drive sync (optional)

Week → Google Drive sync keeps one visible file, `sports-log-data.json`, in your own Google Drive so several devices share the same data. It uses the narrow `drive.file` permission, which only lets the app see files it created itself. You supply your own Google OAuth client ID (set up once in Google Cloud Console, steps are in the app); it is never stored in this repository. If two devices change things at once, sessions logged on either one are kept. The file is in the cloud under your Google account, so skip this if you want everything on-device only.
