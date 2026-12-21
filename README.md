# My Time (installable web app)

## Files
- index.html: the app (all code in one file)
- manifest.webmanifest: name, colours and icons for "Add to Home Screen"
- sw.js: saves a copy so it opens offline
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

## Put it online (Cloudflare Pages, about 5 minutes)
1. Cloudflare dashboard > Workers & Pages > Create > Pages > Upload assets.
2. Name the project (for example `mytime`) and drag in the contents of this folder, so index.html sits at the top level.
3. Deploy. You get an address like mytime.pages.dev.
4. Optional: add a custom domain under Custom domains (for example time.pivotalpresence.com).

Use https only. Installing and offline mode do not work over plain http.

## Install on the client's phone
- iPhone: open the address in Safari > Share > Add to Home Screen. Do this before he logs anything.
- Android: open in Chrome > menu > Install app (or Add to Home screen).

Open it from the home-screen icon from then on.

## Things to know
- Data stays on that phone, inside that installed app. Nothing is sent anywhere.
- On iPhone, the Safari tab and the home-screen app keep separate data. Anything logged in the tab before installing will not appear in the app. Use the gear (Settings) > Copy backup, then Restore, to move it.
- First open shows a week of example data with a banner. Tap Clear to start fresh.
- Ask him to copy a backup from Settings (the gear, top right) about once a week.
- To push an update: change VERSION at the top of sw.js (for example wmtg-v2), redeploy, and installed copies refresh on their next open with a connection.
- Reminders are not part of a web app. Set a recurring phone calendar alert (for example 11:00 and 15:00 on weekdays).

## Coaching practice (coach.html)
- After a session, open time.pivotalpresence.com/coach, type the agreed "When… / I will…" practice, and copy the message to send.
- The client taps the link and confirms. The practice appears at the top of the Log tab with a "Did it" button that counts reps.
- One practice at a time: a new link replaces the current one, which moves to "Earlier practices" on the Patterns tab.
- The practice, rep count and the strategy-time comparison are added to the coaching summary on the Share tab.
- iPhone: links open in Safari, not the home-screen app. The client taps Copy practice, opens My Time, and pastes it under Patterns > My practice.
