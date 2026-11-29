# ant132.github.io

The developer website for every Ant132 app. It does two jobs:

1. **`app-ads.txt` at the domain root** — AdMob verifies every app on the account against
   this one file (`google.com, pub-8312632280680152, DIRECT, f08c47fec0942fa0`). The line is
   per AdMob *account*, not per app, so a new app needs **no change here**. What a new app
   does need: its store listing must point at this domain —
   - App Store Connect → the app → *Marketing URL*: `https://ant132.github.io/`
   - Google Play Console → Store settings → *Website*: `https://ant132.github.io/`
   AdMob crawls the hostname from the listing and checks `/app-ads.txt`. Verification can
   take a day or more after the app is live; check AdMob → Apps → app-ads.txt.
2. **Home page** listing the games. Each game's policy pages live in the separate
   `Ant132/privacy` repo, served at `https://ant132.github.io/privacy/<game>/`.

Adding a game: copy `privacy/2048-cubed/` in that repo, edit, push; add a card here.
