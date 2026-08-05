# Cyber Defense AI — Client Preview (Android)

A **client-preview Android build** of **Cyber Defense AI**, provided for **visual review and
feature demonstration**. This is **not** the final production release.

## 📥 Download

**➡️ [Download the preview APK from the Release page](../../releases/tag/v1.0.0-preview)**

Direct link (current build):
**[CyberDefense-client-preview.apk](https://github.com/Omariko2611/cyber-defense-client-preview/releases/download/v1.0.0-preview/CyberDefense-client-preview.apk)**

The APK is attached to the GitHub **Release** — it is **not** stored in this repository's files.

## ℹ️ About this build

- **What it is:** a preview build for visual review and feature demonstration.
- **Requires:** **Android 7.0 (API 24) or newer**.
- **Signing:** **debug-signed** — this is a client-preview build, **not** the final
  production-signed release.
- **AI:** the assistant is currently a **local rule / heuristic engine** (no cloud AI in this preview).
- **Scan & Hunt:** these features are **simulated** and perform **no live network operations** —
  they are lab/demonstration references only.

## 📲 Installing on an Android phone

1. Open the [Release page](../../releases/tag/v1.0.0-preview) and download `CyberDefense-client-preview.apk`.
2. Tap the downloaded file. Android may say the source isn't allowed — tap **Settings** and
   enable **Allow from this source** (*"Install unknown apps"*), then go back.
3. Tap **Install**, then **Open**. The **Dashboard** ("Cyber Defense AI") appears.
4. If **Play Protect** warns about an unknown-source app, choose **More details → Install anyway**
   (this is expected for a directly-distributed preview).
5. **Signature conflict?** If Android reports *"App not installed"* or a signature conflict, an
   older build is already installed — **uninstall it first**, then install this APK.

Full step-by-step instructions: **[INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md)**.

## 🔒 Verifying your download (optional)

| Property | Value |
|---|---|
| File | `CyberDefense-client-preview.apk` |
| Size | 23,148,263 bytes |
| SHA-256 | `d55f3dd9c8d73de3a463600bb89092619539607173862d3be67910b820af799c` |
| Package | `com.aistudio.cyberdefense.agentic` |
| Version | 1.0 (versionCode 1) |
| Minimum Android | 7.0 (API 24) |

On desktop you can confirm the download with `sha256sum` (Linux/macOS) or
`certutil -hashfile CyberDefense-client-preview.apk SHA256` (Windows).

## ⚠️ Scope

This repository is a **distribution point only**. It intentionally contains **no Android source
code, no build artifacts, and no credentials** — only this README, the installation guide, and
the APK published as a GitHub Release asset.
