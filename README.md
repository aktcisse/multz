# Multz phone app

Multz is the grown-ups' side of Adze. This folder turns Multz into:

1. **A website** (free, on GitHub Pages)
2. **A home-screen app** on any phone (from that website, one tap)
3. **A real app** for the App Store (iPhone) and Google Play (Android), later

All three use the **same files** in `www/`. Change Multz once, and all three get it.

## How it fits together

```
 Claude page (testing copy)          https://claude.ai/artifact/PYG2mwzH4K8YAykkLop1Tu
        │   npm run build  (takes out the developer log-in)
        ▼
 www/   index.html, icon, offline helper
        ├──► GitHub Pages  ──► website + home-screen app (Android and iPhone)
        └──► android/ and ios/ (Capacitor) ──► Google Play and App Store
```

| Part | What it does | Cost |
|---|---|---|
| `www/` | The app itself: Multz page, icons, `manifest.webmanifest` (app name and icon), `sw.js` (opens with no internet) | Free |
| `.github/workflows/website.yml` | Puts `www/` online every time `main` changes | Free (public repo) |
| `android/`, `ios/` | Store apps made with Capacitor. They show the same `www/` files | Store accounts: Apple $99 a year, Google $25 once |
| `tools/` | `build-web.py` (Claude page → website), `make-icons.py`, `check.mjs` (phone-size tests) | Free |
| `store/` | 1024px store icon and phone screenshots | |

## What is NOT in it yet (on purpose)

- **Real log-ins and saving.** They wait for the privacy check (COPPA). The website log-in box says "not open yet". The developer log-in only works in the Claude testing copy.
- **Payments.** Prices are decided ($10 a month parents, $8 a month teachers, 2-week free trial) but paying needs an adult's account and the privacy check first.

When those are ready, the plan is to add a small online database with log-ins (for example Supabase or Firebase) and in-app payments. That is a later step.

## Commands

```
npm install
npm run build     # Claude page copy → www/index.html
npm run icons     # make all icons and splash screens
npm run serve     # try it at http://localhost:8080
npm run check     # test on 4 phone sizes (needs: npx playwright install chromium)
npm run sync      # copy www/ into the Android and iPhone apps (needs Node 24+)
```

See **PUBLISH.md** for the steps to put it online and in the stores.
