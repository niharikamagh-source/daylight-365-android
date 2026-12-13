# daylight 365 — Android Live Wallpaper

This is a native Android Live Wallpaper starter project. It draws the current date, weekday, and a full 12-month calendar directly on the wallpaper canvas. The calendar uses the device's current local date and redraws periodically, so it does not rely on a daily PNG export.

## Features included
- Native Android `WallpaperService`
- Full 12-month calendar with today's date highlighted
- Current date and weekday header
- Year progress and days remaining (leap-year aware)
- Choose a photo from the device using Android's document picker
- Four colour themes: Lavender Dream, Rose Garden, Vanilla Diary, Sage Morning
- Adjustable background blur on Android 12+
- Netlify-ready download page in `netlify-site/`

## Build the APK
1. Upload this project folder to a GitHub repository.
2. Open the repository's **Actions** tab.
3. Run **Build daylight 365 APK** (or push to `main`).
4. Download the `daylight-365-debug-apk` artifact from the completed workflow.
5. Rename `app-debug.apk` to `daylight-365.apk`.

The included GitHub Actions workflow compiles a debug APK. A debug APK is suitable for personal testing; a release APK should be signed before wider distribution.

## Publish the download page with Netlify
1. Put `daylight-365.apk` inside `netlify-site/`.
2. Connect the GitHub repository to Netlify.
3. Netlify will use `netlify.toml` and publish `netlify-site/`.
4. Your Netlify site will show a **Download for Android** link.

Netlify hosts the download page and APK; GitHub Actions compiles the Android app. Netlify does not compile Android source code.

## Install and set wallpaper
1. Open the Netlify download page on your Android phone.
2. Download the APK and install it.
3. Open **daylight 365**.
4. Choose a background photo and a theme.
5. Tap **Set as live wallpaper**, then choose Home screen or Home screen & Lock screen if your phone offers that option.

## Notes
- Photo selection is stored as a persistent Android content URI permission.
- Blur rendering uses Android's `RenderEffect` on Android 12+; older versions show the photo without GPU blur.
- Some manufacturers restrict live wallpaper behaviour or lock-screen live wallpapers.
- This is a first functional version. Additional typography, overlay opacity, photo positioning and richer settings can be added in later versions.
