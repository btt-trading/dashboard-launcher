# Trading Dashboard: home-screen launcher

A small page with its own icon. Add **this page** to your phone's home screen; tapping the icon opens the
Streamlit app. (Streamlit Community Cloud doesn't let an app set its own home-screen icon, so this page does it.)

Files: `index.html` (the page), `manifest.webmanifest` (name and icons for Android), `apple-touch-icon.png`
(iPhone icon), `icon-192.png` / `icon-512.png` (Android icons), `favicon-32.png` (browser tab icon).
No trading code or data is in here.

## 1. Put your app's address in
Open `index.html` and change the one line:

    const APP_URL = "https://btt-trading.streamlit.app/";   (already filled in)

## 2. Put it on GitHub Pages (free)
GitHub Pages is free only for **public** repos, so make a separate small repo for this (not the app's private repo).

1. github.com → **New repository** → owner `btt-trading`, name e.g. `dashboard-launcher`, **Public** → Create.
2. **Add file → Upload files** → drag in all the files from this folder → **Commit changes**.
3. Repo **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** → Save.
4. After a minute the page is at `https://btt-trading.github.io/dashboard-launcher/`.

Note: the repo is public, so anyone who finds it sees the app's address. The app itself still asks for
sign-in if you've limited who can view it in Streamlit (Share → "Only specific people can view this app").

## 3. Add it to the home screen
- **iPhone:** open the GitHub Pages address in **Safari** → Share → **Add to Home Screen** → Add.
- **Android:** open it in **Chrome** → ⋮ → **Add to Home screen** (or Install app).

Tapping the icon opens the dashboard straight away. If the icon still looks old after a change, delete it
from the home screen and add it again (phones keep the old icon).
