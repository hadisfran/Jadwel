# Android app

A small native shell (Java, WebView) that shows the game from `../kids` from the app's own files:
full screen, offline, no browser bar. `WebViewAssetLoader` serves it at
`https://appassets.androidplatform.net/assets/web/index.html`, so progress is kept in that origin's localStorage.

Build (needs JDK 17+ and the Android SDK with platform 36):

```sh
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew bundleRelease assembleRelease
```

Signing reads `keystore.properties` (not in git):

```
storeFile=/path/to/upload-keystore.jks
storePassword=…
keyAlias=upload
keyPassword=…
```

Without it the build is unsigned. Store listing and Play Console answers: [`../store/README.md`](../store/README.md).
