<div align="center">
  <img src="que_icon.jpg" alt="Que Offline Translator Logo" width="128" style="border-radius: 24px;" />
  <h1>Que — 100% Air-Gapped Offline Speech-to-Speech Translator</h1>
  <p><strong>Zero internet permissions. Zero cloud. Zero Google services. 10 spoken languages in one self-contained Android ARM64 APK.</strong></p>

  <p>
    <img src="https://shields.io" alt="Version 0.27.0" />
    <img src="https://shields.io" alt="Air-Gapped" />
    <img src="https://shields.io" alt="Android ARM64" />
    <img src="https://shields.io" alt="10 Languages" />
  </p>

  <p>
    <a href="https://github.com">Download APK</a> •
    <a href="PROJECT_OVERVIEW.md">Features & Security</a> •
    <a href="THIRD_PARTY_LICENSES.md">Third-Party Licenses</a> •
    <a href="LICENSE">EULA</a>
  </p>
</div>

---

> **Verifiable Digital Sovereignty:** Both `INTERNET` and `ACCESS_NETWORK_STATE` permissions are completely omitted from the application manifest. Open **Android App Info → Permissions** on your device after installing to verify that Que physically cannot open a network socket.

## Supported Languages (10 End-to-End Spoken)
- **Dual-Voice (Female & Male):** English, Spanish, French, German, Italian
- **Single-Voice:** Portuguese, Russian, Hindi, Arabic (full RTL layout), Mandarin Chinese

## System Requirements
- **OS:** Android 8.0+ (`arm64-v8a`) — works out-of-the-box on stock Android, GrapheneOS, and CalyxOS
- **RAM:** **6 GB+ RAM minimum** (8 GB+ RAM recommended)
- **Storage:** ~3.5 GB free space

## Download, Verification & Installation
1. **Download:** Grab `Que-Offline-v0.27.0-release.apk` (~1.9 GB) from the [Latest Release](https://github.com).
2. **Verify Authenticity:**
   - **APK SHA-256:** `$(awk '{print $1}' /srv/que-android/app/build/outputs/apk/release/Que-Offline-v0.27.0-release.apk.sha256)`
   - **Signing Certificate SHA-256:** `bf504818e2a60dd4f8db1968e891598ec47785e092fca6767aa771fde0a2813a`
3. **Sideload on Android:** Enable **Install unknown apps** for your file manager or LocalSend. Because Que is distributed outside Google Play, Android Play Protect displays a standard *"Unverified app / Unknown developer"* prompt—tap **Install anyway** to complete setup.

## Disclaimer
**Provided AS-IS Without Warranty:** Que runs compact on-device neural models 100% offline. Automated translations may contain errors or omissions and are **not certified for medical, legal, financial, or life-safety emergency use**.

---
Copyright (c) 2026 Michael Hewson trading as Benchcroft. All rights reserved.
