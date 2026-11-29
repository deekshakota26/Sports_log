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

Every session also records how it felt, a mood emoji and a note.

## Period tracking

Log "Period started" and "Period ended" on Calendar or Plan. It shades the calendar and the Progress charts, and Today shows the day number. It is private and stays on the device.

## Backup and restore

Under **Week → Backup**: Make backup, Copy, Email backup, and Restore from text. The email button opens your mail app and copies the backup to the clipboard, so paste it into the message. It cannot attach a file, and sending it puts a copy in your email account.

## Data versions

The stored data has a library version (`libv`, currently 6). Opening the app upgrades older data automatically and keeps your own exercises, plans and logs.

## Running and updating

Open `index.html` in a browser. To use it as an app on Android, add the page to the home screen from the browser menu. Keep the same address so your data stays with it, since `localStorage` is tied to the page's origin.

## Android app (branch `android-app`)

This branch wraps the same page as a real Android app using Capacitor. The app file lives in `www/index.html`. GitHub Actions builds an installable debug APK on every push: open the Actions tab, pick the latest "Build Android APK" run, and download the `sports-log-apk` artifact. Unzip it, copy `app-debug.apk` to the phone and open it, allowing "install unknown apps" for your file manager or browser when Android asks. Data is stored inside the app, so it does not carry over from the web version: back up there and use Restore from text here.
