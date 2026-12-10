# DCLunatics

A small group trip app for a weekend cruise: squad chat, a shared day-by-day plan, meetups others can join, and a live port-by-port weather forecast.

Hosted on GitHub Pages. Shared data lives in Firebase Firestore (project `dclunatics`) under `squads/<passcode>/`. The Firestore security rules are in `firestore.rules`; paste them into the Firebase console under Firestore → Rules.

Open the site with `?code=<passcode>` to fill in the passcode automatically.
