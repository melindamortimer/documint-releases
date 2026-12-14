# DocuMint PDF Editor

Read, annotate, sign, merge and organise PDFs on your device. Choose your platform below. Downloads and update checks here require no GitHub account.

## Downloads

| Platform | Available here | File |
| --- | --- | --- |
| Android | [Download 0.7.5-alpha](https://github.com/melindamortimer/documint-releases/releases/download/v0.7.5-alpha/DocuMint-0.7.5-alpha-android.apk) · [Release notes and checksum](https://github.com/melindamortimer/documint-releases/releases/tag/v0.7.5-alpha) | APK · Android 7 or newer, ARM64 or x86-64 |
| Windows | [Download 0.4.0](https://github.com/melindamortimer/documint-releases/releases/download/desktop-v0.4.0/DocuMint-0.4.0-win-x64.exe) | EXE · Windows x64 |
| Mac with Apple silicon | [Download 0.4.0](https://github.com/melindamortimer/documint-releases/releases/download/desktop-v0.4.0/DocuMint-0.4.0-mac-arm64.dmg) | DMG · M series |
| Intel Mac | [Download 0.4.0](https://github.com/melindamortimer/documint-releases/releases/download/desktop-v0.4.0/DocuMint-0.4.0-mac-x64.dmg) | DMG · Intel x64 |

[Desktop installation and release notes](https://github.com/melindamortimer/documint-releases/releases/tag/desktop-v0.4.0) · [Desktop checksums](https://github.com/melindamortimer/documint-releases/releases/download/desktop-v0.4.0/SHA256SUMS.txt) · [Android release history](https://github.com/melindamortimer/documint-releases/releases?q=android) · [All public releases](https://github.com/melindamortimer/documint-releases/releases)

Android and desktop have independent versions. Use the platform name and file ending to choose a download. GitHub’s **Source code** archives contain the files in this downloads repository. Choose an installer under **Assets** to get the app.

## Android

The available build is an alpha preview. Save any open changes before installing.

1. Download the APK on your phone. Open it from Downloads in Files or My Files.
2. If Android asks, review the installation permission for the app you used to open the APK. Return to the installer and choose **Install** or **Update**.
3. Open DocuMint. **Settings → Check for updates** shows the installed version and checks for compatible updates. You can also use the update banner.

Install the APK manually once to add update support to older installations. The October 2026 phone test build can be updated in place. Preview installations can receive newer previews and stable releases. Stable installations receive stable releases only.

Android release tags use `vVERSION`. Each release includes a signed `DocuMint-VERSION-android.apk`, a SHA-256 checksum and build information. The in-app updater checks the download hash, package, version and signing certificate before Android asks you to confirm installation.

## Windows and macOS

**Windows** — The installer is unsigned. Compare its SHA-256 checksum with the [published checksums](https://github.com/melindamortimer/documint-releases/releases/download/desktop-v0.4.0/SHA256SUMS.txt) before opening the EXE.

**Mac** — Choose **Apple menu → About This Mac** to check your chip. Download the matching DMG, verify its checksum and drag **DocuMint PDF Editor** into **Applications**. Both Mac builds use an ad hoc signature and have no Apple notarisation. If macOS cannot verify the developer, see the [Mac first-launch steps and Terminal command](https://github.com/melindamortimer/documint-releases/releases/tag/desktop-v0.4.0).

Choose **Settings → Check for updates** to find a newer compatible desktop release. Downloads open in your browser and you run the installer yourself. Desktop releases use `desktop-v` tags. The app only offers stable updates.

## Privacy and licence

Update checks contact GitHub. PDFs and saved signatures stay on your device. This repository holds public download instructions, release notes and installers. The application source and signing keys are maintained separately.

Copyright 2026 Melinda Mortimer · [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE)
