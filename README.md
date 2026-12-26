<div align="center">

# Chamak (चमक)

**Free Pure OLED Wallpapers, Widgets & Open-Source LLM Curated Wallpaper App for Android**

[![Download APK](https://img.shields.io/badge/Download-Chamak%20APK%20(Free)-2dd4bf?style=for-the-badge&logo=android&logoColor=042f2e)](https://github.com/Insiderabhi/chamak/releases/latest)
[![Cost](https://img.shields.io/badge/Price-%E2%82%B90%20%2F%20%240%20Forever%20Free-10b981?style=for-the-badge)](./LICENSE)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=for-the-badge)](./LICENSE)

[⬇ **Download Latest App (.APK)**](https://github.com/Insiderabhi/chamak/releases/latest) · [📦 **View Releases**](https://github.com/Insiderabhi/chamak/releases)

</div>

---

## 3 Simple Features Only

1. **Wallpapers** — Clean 2-column Pure OLED gallery. Tap any wallpaper to preview it on a Lock Screen and set **Lock / Home / Both** (uses native Android `WallpaperManager` inside the APK).
2. **Widgets** — Normal home-screen widgets (`Minimal Clock`, `Weather Card`, `Battery Pill`, `Calendar Day`) with `Glass`, `Light`, and `Dark` theme toggles.
3. **Curated** — Type any command (or tap **Random**) and generate a wallpaper free using an open-source LLM (`₹0 / $0`).

---

## Download & Install APK

1. Open [**GitHub Releases**](https://github.com/Insiderabhi/chamak/releases/latest) on your Android phone.
2. Download **`Chamak.apk`**.
3. Open the file and allow *Install unknown apps* if prompted.
4. Launch **Chamak** — free forever, no ads, no sign-in.

---

## Repository Structure

```text
chamak/
├── index.html                        # Offline-ready Chamak 3-tab app (PWA + APK UI)
├── manifest.json                     # PWA manifest
├── sw.js                             # Offline service worker
├── icon.svg                          # App icon
├── LICENSE                           # MIT License (free forever)
├── .github/workflows/
│   ├── build-apk.yml                 # Auto-builds Chamak.apk & publishes to Releases
│   └── deploy-pages.yml              # Deploys live web app to GitHub Pages
└── android/                          # Native Android Gradle project (Kotlin + WebView + WallpaperManager)
```
