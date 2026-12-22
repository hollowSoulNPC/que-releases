<div align="center">
  <img src="que_icon.jpg" alt="Que Logo" width="128" style="border-radius: 24px;" />
  <h1>Que — Offline Speech-to-Speech Translator</h1>
  <p><strong>Zero internet permissions. Zero cloud. 5 built-in languages + modular offline voice and translation plugins.</strong></p>

  <p>
    <a href="../../releases/tag/v0.37.2">Download Release v0.37.2</a> •
    <a href="#how-to-install--use-plugins">How-To Guide</a> •
    <a href="PROJECT_OVERVIEW.md">Overview</a> •
    <a href="SECURITY_WHITEPAPER.md">Security</a> •
    <a href="THIRD_PARTY_LICENSES.md">Licenses</a>
  </p>
</div>

---

> **Air-Gapped Design:** `INTERNET` and `ACCESS_NETWORK_STATE` permissions are omitted from `AndroidManifest.xml`. Verify in **Android App Info → Permissions** that Que cannot open network sockets.

## Core Languages & Modular Plugins (13 Verified Languages)

- **Built-In Core (`HY-MT1.5-1.8B`):** English (`en`), Spanish (`es`), French (`fr`), Arabic (`ar`), Mandarin (`zh`) — ready immediately with zero downloads.
- **Modular Voice Packs (`.que-lang`):** German (`de`), Hausa (`ha`), Hebrew (`he`), Hindi (`hi`), Italian (`it`), Portuguese (`pt`), Russian (`ru`), Yoruba (`yo`).
- **Modular Engine Pack (`.que-model`):** Meta `NLLB-200-distilled-600M` INT8 ONNX (`nllb-200-600m.que-model`) for 200 languages including Yoruba and Hausa.

### Release Assets (`v0.37.2`)

| File | Size | SHA-256 Prefix |
| :--- | :--- | :--- |
| `Que-Offline-v0.37.2-release.apk` | 1713 MB | `e4dab5d66b8492e9...` |
| `german-de-v1.que-lang` | 60 MB | `66f1d16e09e34178...` |
| `hausa-ha-v1.que-lang` | 108 MB | `e459d67a852e0b56...` |
| `hebrew-he-v1.que-lang` | 60 MB | `646b086ab0b74db5...` |
| `hindi-hi-v1.que-lang` | 60 MB | `0adc01d092a848aa...` |
| `italian-it-v1.que-lang` | 60 MB | `adab2cac1c61aaf0...` |
| `nllb-200-600m.que-model` | 1124 MB | `6696907bcbb95b52...` |
| `portuguese-pt-v1.que-lang` | 60 MB | `04becc4afb2630a6...` |
| `russian-ru-v1.que-lang` | 60 MB | `1240c0b8559d56c9...` |
| `yoruba-yo-v1.que-lang` | 108 MB | `9513f8fc0731f925...` |

---

## How to Install & Use Plugins

### 1. Sideloading Que (`v0.37.2`)
1. Download `Que-Offline-v0.37.2-release.apk` from the [v0.37.2 Release](../../releases/tag/v0.37.2) page (`arm64-v8a`, Android 8.0+, 6 GB+ RAM).
2. Verify SHA-256 checksums before installing:
   - **APK SHA-256:** `e4dab5d66b8492e932b746fd8d615286513468597fa202f043c1fe2e024fa4dc`
   - **Signing Key SHA-256:** `fc957e5e7bb0d98affe212a662080387efd6db9d32694deb2dafd36b9d0025f0`
3. Open the APK in your file manager or LocalSend, allow **Install unknown apps**, and tap **Install anyway** on Play Protect's unknown-developer prompt.
4. Launch Que, grant **Microphone** permission, and wait ~3 seconds for **`Offline Ready`**.

### 2. Adding Language Voice Packs (`.que-lang`)
1. Download any `.que-lang` file from [Releases](../../releases/tag/v0.37.2) to your device.
2. Open **Menu (`☰`) → Language Packs → Add Language** and pick the `.que-lang` file.
3. Select the new language from either speaker pill and tap the mic to translate and speak offline.
4. To remove a pack, tap the **Trash (`🗑`)** icon next to it under **Language Packs**.

### 3. Loading Translation Engine Packs (`.que-model`)
1. Download `nllb-200-600m.que-model` from [Releases](../../releases/tag/v0.37.2) to your device.
2. Open **Menu (`☰`) → Translation Engine → Load Model** and select `nllb-200-600m.que-model`. Que automatically evicts the built-in model from RAM and loads NLLB-200 (~3.5s).
3. Tap the **Trash (`🗑`)** icon next to the loaded engine at any time to evict it and reload the built-in `HY-MT1.5-1.8B` core engine.

---

## Disclaimer & Limitation of Liability

- **Provided "AS IS" Without Warranty:** This software and all neural model packs are provided strictly "AS IS" without any express or implied warranties of accuracy, completeness, reliability, or fitness for a particular purpose.
- **Not Certified for High-Stakes Use:** Automated offline speech recognition and machine translation can produce errors or omissions. Do not use this app for medical, legal, financial, aviation, law enforcement, or life-safety emergencies; always consult a qualified human interpreter.
- **Limitation of Liability:** To the fullest extent permitted by applicable law, Benchcroft and its contributors shall not be liable for any direct, indirect, incidental, consequential, or special damages arising from use of or reliance on this software *(except where liability cannot be excluded under UK law, such as death or personal injury caused by proven negligence or fraud)*.

## License

**Provided AS-IS Without Warranty:** On-device neural models can make errors and are strictly for informal conversational use—not medical, legal, financial, or emergency situations.

Distributed under the Apache License 2.0 • Copyright 2026 Benchcroft (see [LICENSE](LICENSE), [NOTICE](NOTICE), and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)). Official signed release binaries, modular plugin packs, and public documentation are published here; active source development is maintained in a private repository.
