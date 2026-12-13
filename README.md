# Shopwise Android releases

This public repository hosts the Shopwise Android APK and the update manifest read by installed Shopwise apps. The Shopwise application source remains in a separate private repository.

- `latest.json` contains the latest Android version, APK download URL, and release notes.
- GitHub Releases contains the downloadable `Shopwise.apk` files.

When publishing an update, upload a newly signed `Shopwise.apk` to a release, then update `latest.json` on `main` with its version and release notes. Keep the Android signing key consistent so Android accepts the APK as an update.
