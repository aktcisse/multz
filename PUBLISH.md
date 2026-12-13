# How to publish Multz

## Part 1: Website and home-screen app (free, about 5 minutes)

GitHub only makes free websites from **public** repositories. Public means anyone can read the code. That is OK here: the code has no passwords and only made-up students.

1. Open the repository on GitHub.
2. **Settings → General →** scroll to the bottom → **Change visibility → Make public.**
3. **Settings → Pages →** under "Source", pick **GitHub Actions**.
4. Go to the **Actions** tab → **Publish website → Run workflow.**
5. After about a minute, the website is at `https://papecisse-ccdl.github.io/multz/`

### Put it on a phone

- **iPhone:** open the website in **Safari** → tap **Share** → **Add to Home Screen**.
- **Android:** open the website in **Chrome** → tap **⋮** → **Add to Home screen** (or **Install app**).

The Multz icon shows up like a normal app, and it opens even with no internet.

## Part 2: App Store and Google Play (needs an adult)

Store accounts must belong to an adult (18+).

### Google Play (Android)

1. Make a Google Play developer account: $25, one time. https://play.google.com/console
2. Install **Android Studio** and **Node 24**, then in this folder run: `npm install` then `npm run sync` then `npm run android`.
3. In Android Studio: **Build → Generate Signed App Bundle**. Keep the signing key file safe and never put it on GitHub.
4. New personal accounts must run a **closed test with at least 12 testers for 14 days** before the app can go public.
5. Fill in the store page: use `store/icon-1024.png` and the pictures in `store/screens/`.

### App Store (iPhone)

1. Make an Apple Developer account: $99 a year. https://developer.apple.com/programs/
2. You need a **Mac with Xcode** (or a paid cloud build service). Run `npm install`, `npm run sync`, `npm run ios`.
3. In Xcode: pick your team, then **Product → Archive → Distribute App**.
4. Fill in App Store Connect and send it for review.

**Heads-up:** Apple can turn down apps that are "just a website in an app". Before sending Multz to Apple, it should have something extra, like real log-ins or reminders. Google is less strict.

### Things to check before the stores

- App id is `study.letsadze.multz` (from the Adze website name). It can't change after the first upload, so change it in `capacitor.config.json` first if you want a different one.
- Both stores ask for a **privacy policy link**. Multz has a Privacy page; it can be used once it is on the website.
- The stores keep about **15%** of each payment. Prices stay $10 (parents) and $8 (teachers).
