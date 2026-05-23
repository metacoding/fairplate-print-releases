# FairPlate Print — release binaries

Signed APK release assets for [FairPlatePrint](https://github.com/metacoding/FairPlate), the Android agent that runs on Goodcom GT81EZ kitchen printers paired to restaurants on the FairPlate platform.

## What this repo is

This repo exists **solely** to host signed Android APKs publicly so paired devices in the field can download updates without GitHub credentials. The source code, build system, and signing pipeline all live in the private `metacoding/FairPlate` repo.

Each release here is automated:

- A `printer-app-v*` tag pushed on the source repo triggers `printer-app-release.yml`.
- CI builds + signs the APK with the production FairPlate Print signing key.
- CI publishes the APK as the **only asset** on a matching tag here.
- CI also POSTs release metadata (download URL, SHA256, file size) to the dev + prod FairPlate admin libraries; restaurants get the update only after a platform admin assigns it.

## What this repo is NOT

- Not a source mirror. No code.
- Not a place to commit by hand. Releases are automated.
- Not a place to add other files. The repo stays empty between releases.

## Verifying a download

Devices verify each downloaded APK against the SHA256 recorded in the FairPlate admin library, **plus** the Android signing identity (refuses to install with a different keystore). A tampered binary at the same URL is rejected before install.

Curious? You can verify a release manually:

```bash
shasum -a 256 app-release.apk
# compare with the sha256 column in /admin/printer-releases for that version
```

If you find suspicious activity on this repo, contact the FairPlate team.
