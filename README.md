# Bloody Race: Android (APK) project

Wraps the single-file WebGL2 game in `www/index.html` with Capacitor.
The game is fully offline: no external scripts or assets. (Google Fonts are optional; fallback fonts are used offline.)

## Option A: build locally
Requirements: Node 18+, JDK 17, Android SDK (set `ANDROID_HOME`; install platform 34 and build-tools 34).
```bash
bash build-apk.sh
# -> android/app/build/outputs/apk/debug/app-debug.apk
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

## Option B: build in the cloud (no Android SDK needed)
Push this folder to a GitHub repo. The workflow in `.github/workflows/android.yml` builds the APK
and attaches it as a downloadable artifact (Actions tab -> "Build Android APK").

## Option C: Android Studio
`npm install && npx cap add android && npx cap sync android && npx cap open android`, then Build > Build APK(s).

## Signed release / Play Store
Create a keystore (`keytool -genkey -v -keystore bloody.jks -alias bloody -keyalg RSA -keysize 2048 -validity 10000`),
then in Android Studio use Build > Generate Signed Bundle / APK (AAB for Play Store). Package id: `com.bloodyrace.game`.

## Also installable as a PWA
Host `www/` over HTTPS; Chrome on Android offers "Install app" (manifest + service worker included).

## Notes
* The sandbox this was produced in had no Android SDK or network access to Google's servers, so the APK itself was **not** compiled here; the project is untested on a device.
* Touch controls (steering wheel pad, brake, nitro, abilities) appear automatically on touch screens; gamepads also work.
* Quality defaults to Medium on touch devices and Auto Resolution keeps the frame rate smooth. Adjust in Settings.
