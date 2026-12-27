# Que — Project Overview, Security Posture & Market Positioning

## Mission & Vision
Que was built in response to constant data harvesting and surveillance across cloud AI services. The future of AI belongs on-device: **air-gapped, sovereign, independent, and privacy-first.**

## 1. Project Rundown

Que (`v0.38.6`, `versionCode = 47`) is a 100% air-gapped, offline speech-to-speech translator for Android ARM64 that runs speech recognition, neural translation, and multi-gender voice synthesis entirely on-device with zero internet permissions or cloud dependencies.

It turns an Android phone into a standalone, face-to-face interpreter across **5 built-in core languages** (English, Spanish, French, Arabic, and Mandarin) plus **53 modular `.que-lang` voice packs** (61 FLORES-200 core translation locales). Two people sit across from each other with the phone between them—the top panel is rotated 180 degrees for the guest, and the bottom panel sits upright (0 degrees) for the host.

- **4-Thread Native C++ Inference Stack:** Combines `whisper.cpp` (4-thread ARM64 NEON Beam-2 STT), `onnxruntime-android` running built-in `Meta NLLB-200 (600M INT8)` across 4 intra-op threads (`encoder.onnx` + `decoder.onnx`), plus `llama.cpp` (4 threads) for hot-swappable `.que-model` plugins (`HY-MT1.5-1.8B` or `TranslateGemma`), and `Sherpa-ONNX` running `Piper` & `MMS` VITS neural voices across 5 built-in languages and modular `.que-lang` voice packs.
- **Hands-Free Conversation Flow:** Features automatic silence detection (2.0-second VAD stop), 300 ms leading and 500 ms trailing audio padding so first and last syllables never clip, 350 ms `AudioTrack` playback drain protection, script-aware RTL Arabic typography, procedural dark-mode Canvas flags, and a 3-voice LRU RAM cache that keeps memory stable (~2.15 GB `VmRSS` on 6 GB+ RAM devices).
- **Single Self-Contained APK:** Core weights (~1.8 GB release APK) are bundled directly inside the signed release APK—no account sign-up, no model downloads on first launch, and no background services.
- **Deterministic Anti-Hallucination Guardrails (`v0.38.6`):** Enforces a pre-STT low-energy silence gate (`peakRms < 350`), deterministic Whisper decoding (`temperature = 0.0f`, `temperature_inc = 0.0f`, `no_speech_thold = 0.50f`, `entropy_thold = 2.20f`, zero prompt bias), and NLLB-200 `1.2f` repetition penalty with 3-gram loop termination.

## 2. Target Audience (Who It Is Built For)

- **International Travelers & Off-Grid Adventurers:** Works in subway tunnels, remote mountain regions, flights, and countries with expensive roaming or restrictive firewalls.
- **Community & Field Workers:** Enables basic, informal day-to-day communication and general orientation without sending audio to third-party cloud APIs *(not a substitute for certified medical or legal interpreters)*.
- **Journalists, NGOs & Field Researchers:** Protects source confidentiality in regions with state surveillance or unreliable cellular infrastructure.
- **Privacy-Conscious Everyday Users & De-Googled Android Communities (GrapheneOS / CalyxOS):** Designed for users who run hardened Android devices without Google Play Services or cloud speech engines.

## 3. Key Security & Privacy Features

- **Provable Air-Gapped Architecture (`AndroidManifest.xml`):** Both `INTERNET` and `ACCESS_NETWORK_STATE` permissions are completely omitted—Android's OS permission model physically prevents the app from opening a network socket, verifiable directly in **App Info → Permissions**.
- **Zero Google or Big-Tech Runtime Dependencies:** Does not bind to `com.google.android.tts`, Google Speech Services, or cloud telemetry SDKs.
- **Immediate PCM Zeroization & Volatile RAM Storage:** Captured microphone PCM buffers are overwritten with zeros in both C++ and Kotlin immediately after transcription, and conversation history lives strictly in volatile process RAM (wiped with `System.gc()` on **Clear Session** or app exit; `android:allowBackup="false"` blocks cloud/ADB backups).
- **Pre-Load SHA-256 Integrity & Zero-Copy APK Loading:** Whisper loads zero-copy directly from the signed APK, while extracted NLLB-200 ONNX and Piper weights are verified against SHA-256 hashes before loading into native memory.
- **Prompt Isolation, Redacted Logs & `FLAG_SECURE`:** Wraps spoken input in `<source_text>` tags against prompt injection, redacts spoken transcripts from diagnostic logs, disables debuggers (`isDebuggable = false`, R8-minified), and includes an in-menu `FLAG_SECURE` toggle that blocks screenshots and screen recording.

## 4. Marketing & Positioning Strategy

**Core Positioning Statement:**
"The offline interpreter that physically cannot spy on you—zero internet permissions, zero cloud, zero subscriptions."

**Key Messaging Pillars:**
1. **"Check the Permissions" Proof:** Encourage users to open Android App Info and see no network permissions requested—tangible proof that conversations never leave the phone.
2. **"Works Where Signal Dies":** Highlight airplane-mode, subway, rural travel, and disaster-response reliability where cloud translators fail.
3. **"Face-to-Face Ergonomics":** Showcase the split 180-degree dual-mic design with procedural country flags and Female/Male neural voices—built for real human eye contact rather than passing a phone back and forth.

**Primary Distribution Channels:**
- **GitHub Releases & Direct Sideload:** Ideal for privacy-focused users, travelers, and de-Googled Android communities (GrapheneOS and CalyxOS) seeking a verifiable, single-file offline interpreter with SHA-256 checksums.

---

## Competitive Positioning & Differentiation

Que occupies a distinct niche as the only Android speech-to-speech translator offering an **OS-enforced, zero-network air-gap** alongside a built-in 61-locale NLLB-200 neural core and self-contained offline plugins.

| Category / Alternative | Offline Capability | Network Permissions | Que's Advantage |
| :--- | :--- | :--- | :--- |
| **Open-Source Local Apps** (e.g., RTranslator) | Local Whisper + NLLB / LLM models | **Requires `INTERNET`** (in-app model downloads) | Que omits `INTERNET` completely—eliminating network attack surface via self-contained `.que-lang` / `.que-model` packs. |
| **Big Tech Apps** (Google / Apple Translate) | Optional ~50 MB offline packs | **Requires `INTERNET`** + Google Play Services | Runs standalone on de-Googled OSes (GrapheneOS / CalyxOS) with zero dependency on `com.google.android.tts` or cloud accounts. |
| **Commercial Subscription Apps** (iTranslate, MS Translator) | Paid-tier offline packs | **Requires `INTERNET`** (accounts & telemetry) | 100% open-source (`Apache-2.0`), zero subscriptions, and zero telemetry collection. |
| **Dedicated Hardware** (Pocketalk, Vasco, Timekettle) | Mixed (cloud-dependent for full coverage) | **Cloud / eSIM dependent** (£150–£400 hardware) | Delivers 61-locale translation and 53 modular voice packs directly on the user's existing Android handset at zero hardware cost. |

### Core Strategic Pillars
- **Kernel-Enforced Air-Gap:** Omitting `INTERNET` and `ACCESS_NETWORK_STATE` from `AndroidManifest.xml` guarantees at the OS permission level that voice biometrics and transcripts never leave the device.
- **De-Googled Android Native:** Engineered specifically to run without Google Play Services, cloud TTS engines, or proprietary vendor SDKs.
- **Zero-Server Modularity:** Combines an out-of-the-box 61-locale `NLLB-200` core with SHA-256 verified `.que-lang` voice packs and hot-swappable `.que-model` translation engines.
