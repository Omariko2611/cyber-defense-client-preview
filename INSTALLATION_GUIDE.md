# Cyber Defense AI — Installation Guide (Client Preview)

This is a **client-preview build** for download, installation, and visual review.
It is **not** the final production-signed release.

**File:** `CyberDefense-client-preview.apk`
**App name on device:** Cyber Defense AI
**Supported Android:** Android 7.0 (Nougat, API 24) or newer.

---

## 1. Download the APK
Copy `CyberDefense-client-preview.apk` to your Android phone — via USB, Google Drive,
email attachment, or a direct file transfer. Note where it saved (usually the **Downloads** folder).

## 2. Allow installing from this source
Because the app is delivered directly (not via the Play Store), Android asks for a one-time permission:

1. Tap the downloaded APK. Android shows: *"For your security, your phone is not allowed to install unknown apps from this source."*
2. Tap **Settings**.
3. Turn on **Allow from this source** (for the app you downloaded with — e.g. Files, Chrome, or Drive).
4. Press back — installation continues.

*(Path may vary by phone: Settings → Apps → Special access → Install unknown apps.)*

## 3. Install and open
1. Tap **Install**.
2. When it finishes, tap **Open**.
3. The **Dashboard** ("Cyber Defense AI — Autonomous Security System") appears.

## 4. If you see a Play Protect warning
Google Play Protect may show *"Unsafe app blocked"* or *"App scanned"* simply because the
APK is not distributed through the Play Store. This is expected for a preview build.

- Tap **More details → Install anyway** (wording varies by device), or
- Tap **OK / Got it** to dismiss the scan notice.

The app requests only two network permissions (INTERNET, ACCESS_NETWORK_STATE) and works
fully offline for this preview.

## 5. If Android reports a "signature conflict" / "App not installed"
This happens if a **different build** of the same app is already on the device.
Uninstall the old one first, then reinstall:

1. Settings → Apps → **Cyber Defense AI** → **Uninstall** (or long-press the icon → Uninstall).
2. Reinstall `CyberDefense-client-preview.apk` from step 3.

## 6. What you can review in this preview
- **Dashboard** — system status, defense depth, threat counts, active agents.
- **AI Console**, **Agent Skills**, **Egyptian** (hidden-vault), **Approvals** — via the bottom tabs.
- **Emergency Kill Switch** — engage/disengage; the halted state persists across app restarts.
- **Human-in-the-Loop Approvals** — offensive/red-team operations stay **pending** until a human approves; nothing executes automatically.

## 7. Uninstalling
Settings → Apps → **Cyber Defense AI** → **Uninstall**, or long-press the app icon → **Uninstall**.

---

**Reminder:** This preview APK is **debug-signed** for review only. Do not publish it to any
app store or distribute it as a production release. A production build must be signed with a
secure release keystore (not included in this package).
