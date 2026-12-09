# LUX RED

A minimal black-and-red Android device dashboard.

## Current direction

- Real-time clock and date
- Battery level, charging state, and temperature
- RAM usage
- Internal storage usage
- Home-screen widget
- Manual refresh
- GitHub Releases update checker (implementation in progress)

## Design

Minimal, dark, and practical. No root access, paid hosting, or AI features are required.

## Android compatibility

Designed for modern Android devices. The app requests only the permissions needed for its current features.

## Update system

The app checks this repository for a release manifest at:

`update.json`

A production update manifest and APK download will be published only after a signed release APK is available. Android will always require the user's approval to install an update.

## Development status

This repository is being prepared for the app source and release workflow. The Android project currently lives in the CodeAssist workspace.

## Safety

Never commit signing keys, keystore passwords, access tokens, or other credentials.
