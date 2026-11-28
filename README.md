# ServicePro Hisab

A simple lending book for phones. Add friends, relatives and others, record each amount
as **− I gave** (money out, they owe you) or **+ I got** (money in, you owe them), and see
each person's running balance, a day book, and the overall net. NPR is the default currency.

One code base (`www/`) ships three ways:

| Way | What clients do | Needs |
|---|---|---|
| Installable web app | Open a link, tap "Add to Home screen" | Any HTTPS hosting (GitHub Pages workflow included) |
| Android app | Install from Google Play | Google Play Console account |
| iPhone app | Install from the App Store | Apple Developer Program + a Mac (or a cloud Mac build service) |

Data is stored only on the client's own phone (Capacitor Preferences in the apps,
browser storage on the web). Clients can save or share a backup file from Settings.

## Links for clients

- Web app: https://arshadansari-glitch.github.io/servicepro-hisab/
  (Android: open in Chrome and tap **Install app**. iPhone: open in Safari, tap **Share**, then **Add to Home Screen**.)
- Android file: https://github.com/arshadansari-glitch/servicepro-hisab/releases/latest/download/servicepro-hisab.apk
  (open it on the phone and allow installing from this source)

Every push to `main` rebuilds both. The APK is signed with the ServicePro key kept in the
repository secrets `HISAB_KEYSTORE` and `HISAB_KEYSTORE_PASSWORD`, so new versions install
over old ones without losing anyone's records. Never lose or change that key.

## Project layout

- `www/` the app itself (plain HTML, CSS and JavaScript, fonts bundled so it works offline)
- `android/` native Android project (Capacitor 8)
- `ios/` native iOS project (Capacitor 8, Swift Package Manager)
- `assets/` source icon and splash images; `npm run assets` regenerates all sizes
- `.github/workflows/` automatic builds: Android test APK, iOS simulator check, web publish

App id: `com.servicepro.hisab`. Change it in `capacitor.config.json` **before** the first
store upload; it can't change afterwards.

## Build it yourself

```bash
npm ci
npx cap sync
npm run android   # opens Android Studio: Build > Generate Signed Bundle (AAB) for Play
npm run ios       # opens Xcode on a Mac: Product > Archive, then upload to App Store Connect
```

After any change in `www/`, run `npx cap sync` before building the apps.

## Store checklist

**Google Play** (one-time USD 25 fee)
1. Create a Play Console developer account. As an organization (ServicePro) you need a
   D-U-N-S number; a new personal account must run a closed test with at least 12 testers
   for 14 days before it can publish to everyone.
2. Create an upload key (keep the `.jks` file and passwords safe and private), build a
   signed **AAB**, and upload it.
3. Fill in the store listing, content rating, Data safety form ("no data collected; data
   stays on device"), and a privacy policy URL.

**Apple App Store** (USD 99 per year)
1. Join the Apple Developer Program (as an organization this also needs a D-U-N-S number).
2. On a Mac with Xcode, open `ios/App/App.xcodeproj`, choose your team under Signing,
   then Archive and upload. Without a Mac, a cloud build service (Codemagic, Ionic Appflow
   or Expo EAS-style services) can build and upload for you.
3. In App Store Connect add screenshots, the privacy "nutrition label" (no data collected),
   a privacy policy URL, and submit for review. Use TestFlight first to try it on iPhones.
