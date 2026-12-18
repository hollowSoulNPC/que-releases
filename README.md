<div align="center">
  <img src="que_icon.jpg" alt="Que Offline Translator Logo" width="128" style="border-radius: 24px;" />
  <h1>Que — 100% Air-Gapped Offline Speech-to-Speech Translator</h1>
  <p><strong>Zero internet permissions. Zero cloud. Zero Google services. 10 spoken languages in one self-contained Android ARM64 APK.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-0.27.0-2563EB?style=for-the-badge" alt="Version 0.27.0" />
    <img src="https://img.shields.io/badge/Network-Air--Gapped-22C55E?style=for-the-badge" alt="Air-Gapped" />
    <img src="https://img.shields.io/badge/Platform-Android_8.0%2B-161920?style=for-the-badge" alt="Android ARM64" />
    <img src="https://img.shields.io/badge/Languages-10_Spoken-2563EB?style=for-the-badge" alt="10 Languages" />
  </p>

  <p>
    <a href="https://github.com/releases/tag/v0.27.0/releases/tag/v0.27.0">Download APK</a> •
    <a href="PROJECT_OVERVIEW.md">Features & Security</a> •
    <a href="THIRD_PARTY_LICENSES.md">Third-Party Licenses</a> •
    <a href="LICENSE">EULA</a>
  </p>
</div>

---

> **Verifiable Digital Sovereignty:** Both `INTERNET` and `ACCESS_NETWORK_STATE` permissions are completely omitted from the application manifest. Open **Android App Info → Permissions** on your device after installing to verify that Que physically cannot open a network socket.

## Why Que Exists
Que was built in response to constant data harvesting and surveillance across cloud AI services. Every time we speak into a cloud translator, our voices, conversations, and personal context are streamed to remote servers, logged, and monetized.

**The future of AI belongs on-device: air-gapped, sovereign, independent, and privacy-first.** Que puts full speech recognition, neural translation, and multi-gender voice synthesis directly in your pocket—with zero network permissions and zero external dependencies.

## Supported Languages (10 End-to-End Spoken)
- **Dual-Voice (Female & Male):** English, Spanish, French, German, Italian
- **Single-Voice:** Portuguese, Russian, Hindi, Arabic (full RTL layout), Mandarin Chinese

## System Requirements
- **OS:** Android 8.0+ (`arm64-v8a`) — works out-of-the-box on stock Android, GrapheneOS, and CalyxOS
- **RAM:** **6 GB+ RAM minimum** (8 GB+ RAM recommended)
- **Storage:** ~3.5 GB free space

## Download, Verification & Installation
1. **Download:** Grab `Que-Offline-v0.27.0-release.apk` (~1.9 GB) from the [v0.27.0 Release Page](https://github.com/releases/tag/v0.27.0/releases/tag/v0.27.0).
2. **Verify Authenticity:**
   - **APK SHA-256:** `5a4d45f60b9a4d7f3b5ad3bd8ea4dba562a0098601934cb38c87c4824b796078`
   - **Signing Certificate SHA-256:** `fc957e5e7bb0d98affe212a662080387efd6db9d32694deb2dafd36b9d0025f0`
3. **Sideload on Android:** Enable **Install unknown apps** for your file manager or LocalSend. Because Que is distributed outside Google Play, Android Play Protect displays a standard *"Unverified app / Unknown developer"* prompt—tap **Install anyway** to complete setup.

## Disclaimer
**NO WARRANTY ("AS-IS"):** Que is provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, accuracy, reliability, or non-infringement. **NOT FOR MEDICAL, LEGAL, FINANCIAL, OR EMERGENCY USE:** Que relies on compact, probabilistic on-device neural models (`whisper.cpp` and `Gemma-3-1B-IT`) that can hallucinate, omit words, or mistranslate meaning, and is strictly for informal conversational use. Nothing produced by Que constitutes professional medical, legal, or financial advice. To the maximum extent permitted by law, Michael Hewson trading as Benchcroft shall not be liable for any direct, indirect, incidental, special, consequential, or exemplary damages arising from the use or inability to use Que *(except where liability cannot be excluded under applicable law)*. See [SECURITY_WHITEPAPER.md](SECURITY_WHITEPAPER.md).

---
Copyright (c) 2026 Michael Hewson trading as Benchcroft. All rights reserved.
