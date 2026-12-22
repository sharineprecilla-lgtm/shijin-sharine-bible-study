# Growing Together in Christ — Shared Progress App

30-day devotional PWA for Sharine and Shijin (23 Dec 2026–21 Jan 2027).

## Firebase setup

The app is configured for the Firebase project `sharine-shijin-bible-study` and its Realtime Database.

1. Firebase Console → Build → Authentication → Sign-in method → enable **Anonymous**.
2. Firebase Console → Build → Realtime Database → Rules. Publish the rules in `database-rules.json`.
3. Create a long, random couple code of at least 24 characters and share it privately with only the two participants. Do not use a name, wedding date, phone number, or other guessable phrase.

**Security note:** These rules require Firebase sign-in but use the private room code as the room identifier. Anyone who obtains the exact room code can access that room. Do not put sensitive information in the database. For stronger identity-based access, a further authentication/authorization layer is needed.

## Publish with GitHub Pages

1. On a computer, download and extract the ZIP.
2. Sign in at https://github.com/ and create a new **public** repository named `sharine-shijin-bible-study`.
3. Choose **Add file → Upload files** and upload the six app files from the extracted folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, and `README-SETUP.md`. (You may also upload `database-rules.json`.)
4. Click **Commit changes**.
5. Open repository **Settings → Pages**.
6. Under **Build and deployment**, select **Deploy from a branch**; choose branch `main` and folder `/ (root)`, then **Save**.
7. Wait for GitHub Pages to publish. The URL will normally be `https://YOUR-GITHUB-USERNAME.github.io/sharine-shijin-bible-study/`.
8. Open that URL on both phones. Each person selects their name, enters the exact same private couple code, and taps **Connect shared progress**.
9. Install on Android: Chrome menu → Install app / Add to Home screen. On iPhone: open in Safari → Share → Add to Home Screen.

## Notes

- Progress is stored separately for each participant and the couple total is calculated from both lists.
- Each phone must be online for live cloud synchronisation.
- The prayer journal remains local to each device in this version.
- Scheduled push notifications are not implemented yet. The reminder panel does not schedule 8 AM/8 PM background notifications.
