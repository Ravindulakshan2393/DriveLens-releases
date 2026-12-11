# DriveLens — Releases

Public download page and privacy policy for **DriveLens**, an independent Google
Drive gallery by **Athene Lab**.

- **Download:** see [Releases](https://github.com/Ravindulakshan2393/DriveLens-releases/releases/latest)
- **Privacy Policy:** https://ravindulakshan2393.github.io/DriveLens-releases/privacy.html
- **Website:** https://ravindulakshan2393.github.io/DriveLens-releases/

This repository contains **build outputs and legal pages only**. The application
source code is kept in a separate private repository.

## Requirements

- Android 8.0 (API 26) or newer
- A Google account
- Google Drive (the app uses Google's Picker with per-file access)

## Install

1. Download the `.apk` from the latest release.
2. Allow *Install unknown apps* for the browser or file manager when prompted.
3. Open DriveLens, accept the privacy note, sign in, then **Choose from Drive**.

Inside the picker, open a folder and tap **Select all** to grant the whole folder
at once. New files are added later with **Add more from Drive**.

## Updates

Android does not auto-update sideloaded apps. Install the newer APK over the old
one — the signing key is unchanged, so your session and settings are kept.
Release notes list what changed in each version.

## Verify a download

Each release lists the APK's SHA-256. On Windows:

```powershell
Get-FileHash .\DriveLens-1.7.1-release.apk -Algorithm SHA256
```

## Legal

DriveLens is an independent app and is not affiliated with or endorsed by Google
LLC. Google Drive is a trademark of Google LLC.

© 2026 Athene Lab. All rights reserved.
