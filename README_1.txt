JOHN'S TAKE - installable phone app with an offline library
===========================================================

What this is
  The same app, packaged so it installs on a phone like a normal app and works
  with no internet. It shows John's library (every post he has uploaded, with
  photos) and keeps it on the phone so you can read and learn offline.
  You can also add your own posts; those stay on your phone only.

Files (keep them together in one folder)
  index.html, manifest.webmanifest, sw.js, library.json, icon-192.png, icon-512.png

PART 1 - Put the app on GitHub Pages (free)
  Do this on github.com in a phone or computer browser (the GitHub app cannot
  host a site by itself).
  1. Sign in at github.com and create a new repository, for example
     "johns-take". Make it Public (free Pages needs public).
  2. Open the repository, choose Add file > Upload files, and upload all 6
     files from this folder. Commit the changes.
  3. Open Settings > Pages. Under "Build and deployment" choose
     "Deploy from a branch", pick the main branch and the / (root) folder,
     then Save.
  4. After a minute your app is at
     https://YOUR-NAME.github.io/johns-take/

  Note: a GitHub Pages site is public. Anyone with the link can open the app
  and read library.json, including the photos in it.

PART 2 - Install it on the phone
  Android (Chrome): open your link, tap the three-dot menu, then
    "Install app" (or "Add to Home screen").
  iPhone (Safari): open your link, tap Share, then "Add to Home Screen".
  Open it once with internet. It then loads the library and keeps it offline.

PART 3 - Add new posts to the offline library (John does this)
  1. Open John's Take in Claude (the online version) and post as usual.
  2. Tap "Export for offline app". It saves library.json with every post and
     photo. (Do this in a web browser or the Claude iPhone app. Some Claude
     Android apps cannot save files.)
  3. On GitHub open your repository, choose Add file > Upload files, upload
     the new library.json, and Commit. It replaces the old one.
  4. Anyone who opens the installed app while online gets the new posts
     automatically, marked "New".

  No GitHub? Send library.json to friends directly (for example by
  WhatsApp). In the installed app they tap "Import backup" and choose it.

Your own posts
  Use "Export backup" now and then to keep a copy of the posts you made.
  Library posts are not part of that backup because they come from John.
