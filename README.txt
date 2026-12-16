MZDY 2.1 workflow update
========================

Upload `.github/workflows/build.yml` to your GitHub repository, replacing the existing workflow.
Then open Actions -> Build MZDY -> Run workflow.

This workflow:
- Refreshes the existing WebView UI with a dark navy/black glass style.
- Adds Telegram to the selectable service list and domain test list.
- Removes the embedded PKCS12 keystore line and uses Gradle's normal debug signing.

Important:
- This is a workflow source update, NOT a compiled APK.
- The GitHub integration currently permits reading but rejects repository writes (HTTP 403),
  so this file could not be committed or built on your behalf.
- The Telegram entry adds service domains to the existing test mechanism; real-world
  Telegram operation must still be verified on-device.
- Existing app-level behavior (VPN service, quick tile, background operation) is inherited
  from the upstream app and is not certified by this visual patch.
