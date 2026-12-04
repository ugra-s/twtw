# GIF2Sticker
Native Android app, Android 10+. Prototype source, not yet built or device-tested.

## Build APK without Android Studio
1. Create a private repository at https://github.com/new (no initial README needed).
2. Extract this ZIP. Upload the **contents** of GIF2Sticker, preserving folders, including `.github/workflows/build.yml`. GitHub web upload may skip hidden folders: create that workflow file manually via Add file > Create new file if necessary and paste its contents.
3. Open Actions > Build Android APK > Run workflow (or open the push-triggered run). If Actions is disabled, enable it in repository settings.
4. When the job succeeds, download GIF2Sticker-APK from Artifacts, unzip it, and transfer app-debug.apk to your phone. Permit installation from the chosen file manager when Android prompts you.

Alternatively, open the project in Android Studio with JDK 17, Android SDK 35 and Gradle 8.9.

## Use
Share a public X post using Android's share menu, or paste its URL. Fetch, preview, save a real GIF or original MP4, or convert into an animated sticker. Repeat for three stickers; WhatsApp requires 3–30 per pack. Tap Add pack to WhatsApp. Packs are stored privately on the phone. New packs are created when a pack reaches 30 stickers.

## Limitations
- FxTwitter is an unofficial third-party public API; it receives the post ID and may fail or change. Protected posts are unsupported. Media downloaded from video.twimg.com.
- Native translucent gradient styling approximates Liquid Glass; no true background refraction. GIF export uses 320x320, 8 fps, a basic 256-color palette and black letterboxing. Sticker output is 512x512, at most 10 seconds, with adaptive quality/frame rate; complex animations may fail the size cap.
- Source only: no verified APK, no Android SDK here. Build, X lookup, GIF decoding, sticker conversion and WhatsApp import require device testing. Debug APK signing is for personal testing; separate CI builds can have different keys and require uninstalling the previous version (which deletes local packs).
- Save only media you are allowed to download and share. No affiliation with X or WhatsApp.

References: https://github.com/WhatsApp/stickers/tree/main/Android ; https://github.com/FxEmbed/FxEmbed/wiki/Status-Fetch-API
