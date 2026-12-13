# Solitaire APK

## Easiest: build online (no Android Studio)
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (including the hidden .github folder).
3. Open the repo's Actions tab, wait for "Build APK" to finish (about 5 minutes).
4. Open the finished run, download the "Solitaire-APK" artifact, unzip it, and send app-debug.apk to your phone.
5. Tap the APK and allow "Install unknown apps" when asked.

## Or build on your computer
Needs Node 18+, JDK 17 and Android Studio.
    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

The app icon comes from the PNGs in the assets folder; replace them to change it.
