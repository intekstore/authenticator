# Authenticator

**Your 2FA. Offline & secure.**

Authenticator is an Android app that creates two-step verification (2FA) codes on your phone. It needs no internet connection, no account and no cloud. Your accounts stay on your device, encrypted.

Made by **Inteksoft Solutions**, Chennai, India.

![Authenticator cover](assets/cover.png)

## Features

- **Works offline.** Codes are calculated on the phone from your key and the time. The app does not request internet access.
- **Add accounts easily.** Scan a QR code with the camera or from a saved image, or type the setup key.
- **Standard time-based codes.** Works with any service that supports an authenticator app. Each account shows its code with a countdown ring.
- **Tap to copy.** Tap an account to copy its code (can be switched off in Settings).
- **Search, edit and delete** accounts.
- **App lock.** PIN, pattern or fingerprint, with auto-lock (immediately, 1 minute or 5 minutes).
- **Encrypted backup and restore.** Save an encrypted file protected by a password you choose, and restore it on a new phone.
- **Password generator.** Create passwords from 8 to 64 characters, choosing uppercase, lowercase, numbers, symbols and an option to avoid look-alike characters. Works offline and uses Android's secure random generator.
- **Light, dark or system theme.**
- **English and Tamil.**

## Security and privacy at a glance

| Area | What the app does |
| --- | --- |
| Network | No internet permission. Nothing is sent anywhere. |
| Storage | Accounts are encrypted with AES-256-GCM. The key is held in the Android Keystore. |
| Backups | Encrypted file protected by your own password. The password is never stored and cannot be recovered. |
| Screen | Screenshots and screen recording are blocked inside the app. |
| Clipboard | Copied codes are marked as sensitive. Other apps may still read the clipboard. |
| Data collection | None. No analytics, ads or tracking. |

The full Privacy Policy and Terms of Service are inside the app: **Settings → About App**.

## Screens

Screens below use sample accounts.

| | | | |
| --- | --- | --- | --- |
| ![Home](assets/screenshots/01-home.png) | ![Add account](assets/screenshots/02-add-account.png) | ![Password generator](assets/screenshots/03-password-generator.png) | ![Backup and restore](assets/screenshots/04-backup-restore.png) |
| Home | Add account | Password generator | Backup and restore |
| ![Backup password](assets/screenshots/05-backup-password.png) | ![Settings](assets/screenshots/06-settings.png) | ![Privacy policy](assets/screenshots/07-privacy-policy.png) | ![Dark theme](assets/screenshots/08-home-dark.png) |
| Backup password | Settings | Privacy policy | Dark theme |

> **Note:** these eight images are rendered illustrations of the app's screens, built from the app's own colours, layout and text. They are not captures from a phone. Before publishing to an app store, replace them with real device screenshots using the same file names.

## Requirements

- Android 8.0 (API 26) or later
- Current version: **1.0.0** (version code 1)
- Package name: `com.inteksoft.authenticator`

## Building the app

1. Open the project folder in **Android Studio** and let Gradle sync.
2. Connect a device or start an emulator running Android 8.0 or later.
3. Choose **Run**, or use **Build → Build Bundle(s) / APK(s)** to create an installable file.

Main source files are in `app/src/main/java/com/inteksoft/authenticator/`:

- `MainActivity.java` — screens, navigation and dialogs
- `Otp.java` — time-based one-time code generation
- `Store.java` — encrypted storage

## Files in this package

```
index.html               Official app introduction web page (open in any browser)
README.md                This file
RELEASE_NOTES.txt        Release notes for version 1.0.0
assets/
  cover.png              Cover photo, 1920 x 1080
  feature-graphic.png    Store feature graphic, 1024 x 500
  icon-1024.png          App icon with rounded corners, 1024 x 1024
  icon-512.png           App icon with rounded corners, 512 x 512
  playstore-icon-512.png App icon, square, for store listings, 512 x 512
  logo-shield.png        Shield logo with transparent background
  favicon.png            Web page icon
  screenshots/           Eight app screens, 1080 x 2340
  fonts/                 DM Sans (SIL Open Font License) used by the web page
```

### Publishing the web page

`index.html` is a single static page. Upload the whole folder, keeping `assets/` next to it, to any web host. The **Get the app** buttons currently open an email request to the support address. When the app is published, change the two `mailto:` links with the text "Get the app" to your Play Store or download link.

The live code in the hero and the password generator on the page are demonstrations that run in the visitor's browser. The code uses a demo key, not a real account.

## Support

Email **inteksoft@proton.me**. Please include your Android version and what you were doing.

## About Inteksoft

Inteksoft Solutions, Chennai, India, designs and builds websites, web portals, Android apps and brands. Visit [inteksoft.in](https://inteksoft.in).

&copy; 2026 Inteksoft Solutions. All rights reserved.
