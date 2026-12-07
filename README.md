# procraft-private

Private build of ProCraft with Procreate Pocket's pictures inside the app.

- `.github/workflows/build-apk.yml` builds the APK (same app id and signing key as the builds so far, so it installs over them).
- `pocket/images` and `pocket/thumbnails` hold the pictures of Procreate Pocket as its own file (the .ipa) has them: the 280 shapes and grains its brushes name, and its 321 small pictures. They belong to Savage Interactive: this repository must stay private, and the APK it builds is for the phone of the person who has Pocket's file, not for sharing.
