# FitFuel

A food, water and workout tracker that installs on your phone like an app. It is a static web app: no server, no build step.

## Put it on GitHub and use it

1. Create a new repository on GitHub (for example `fitfuel`). Public is fine.
2. Upload all files in this folder to the root of the repository: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, then Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/fitfuel/`.
5. Open that address in Chrome on your phone, open the menu, and choose "Install app" or "Add to Home screen". On iPhone use Safari, Share, "Add to Home Screen".

Pages serves the app over HTTPS, which installing and notifications need.

## What works

- Food log with calories, protein, carbs, fat, sugar, fibre, vitamins and minerals, with percentages of your daily targets
- Goals you can combine, food suggestions by meal and nutrient, "My kitchen", eating-out dishes, recipe calculator
- Bodyweight workouts, stretching routines, a daily checklist, workout timing matched to what you ate
- Body measurements, body type estimate, dated photos, medical records
- Watch data you enter or import as CSV: steps, resting heart rate, blood oxygen, sleep and sleep stages, stress and recovery, with a daily readiness score that adjusts workout advice
- Water reminders with Drank and Not yet buttons, a compact view at `#glance`, and a calendar file for phone and watch alerts
- Works offline after the first visit

## Limits

- Your data is stored in this browser on this phone. Use Profile, Backup, Export my data to keep a copy. Photos are not in the backup.
- Reminders inside the app need the app to be running. For alerts that always arrive, use "Add alerts to my calendar" in Profile. Your phone sends them to a paired watch.
- Reminder buttons on the phone notification (Drank, Not yet) work on Android Chrome while the app is still running in the background.
- It cannot read a smartwatch directly. Google shut down the old Fitbit web API on 2 November 2026, its replacement (Google Health API) needs an approved app, and Health Connect on Android has no web access. A live link needs a separate native Android app. For now, enter your watch numbers or import a CSV file.
- It cannot show screens on the watch. Calendar alerts and Android notification buttons mirror to a paired watch.
- The Claude-powered features from the Claude-hosted version (recipe ideas, food estimates, advice from medical results) and account sync are not included here.
- Nutrition values are typical estimates. Health flags use common adult ranges and are not a diagnosis.

## Updating

Replace `index.html` in the repository. If the old version keeps showing, change `CACHE='fitfuel-v1'` in `sw.js` to `fitfuel-v2` and commit.

## Health alerts and editing records
- Medical records can be edited (Body tab, Edit button).
- Red alerts compare today's food with your targets and medical results (sugar, carbs, fat, iron). Each red alert is sent once. Allow notifications to get the phone and watch pop-up. Notification colour is set by the phone and watch, so the red appears inside the app and as a red circle in the alert title.
