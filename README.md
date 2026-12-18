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
    <a href="#1-live-features">Features</a> •
    <a href="#2-supported-languages--voice-models-10-languages">Languages & Voices</a> •
    <a href="#3-project-file-structure--key-files">Architecture</a> •
    <a href="PROJECT_OVERVIEW.md">Security & Market Overview</a> •
    <a href="THIRD_PARTY_LICENSES.md">Licenses</a>
  </p>
</div>

---

> **Verifiable Digital Sovereignty:** Both `INTERNET` and `ACCESS_NETWORK_STATE` permissions are completely omitted from `AndroidManifest.xml`. Open **Android App Info → Permissions** on your device to verify that Que physically cannot open a network socket.

### Why Que?
- **Works Out-of-the-Box on De-Googled Android (GrapheneOS / CalyxOS):** Bundles `whisper.cpp` (ARM64 NEON), `Gemma-3-1B-IT` (`llama.cpp`), and `Sherpa-ONNX` + `Piper` neural voices inside a single APK—no model downloads or `com.google.android.tts` required.
- **Face-to-Face Ergonomics:** `180°`-rotated Guest card + upright `0°` Host card with procedural dark-mode flags, RTL Arabic support, and Female/Male neural voice switching.
- **Hardened OpSec:** Zero-copy signed APK asset `mmap`, pre-load SHA-256 weight verification (`ModelIntegrity.kt`), immediate C++/Kotlin PCM audio zeroization, and optional `FLAG_SECURE` screenshot blocking.

**System Requirements:** Android 8.0+ (`arm64-v8a`) • **6 GB+ RAM minimum** (8 GB+ recommended; ~2.15 GB active `VmRSS`) • ~3.5 GB free storage.

---

## 1. Live Features

- Speech-to-Text (whisper.cpp): Runs ggml-base.bin (148 MB) natively in C++ with ARM64 NEON, Beam Search (beam_size = 2), and multilingual punctuation prompting.
- Hands-Free VAD & Audio Padding: Captures 16 kHz mono PCM, auto-stops after 1.8s of silence (RMS <= 200), and prepends/appends 300ms silence padding to prevent first/last syllable clipping.
- Neural Translation (llama.cpp + Gemma-3-1B-IT): Runs translator.gguf (769 MB) natively in C++ with Gemma chat templates and greedy decoding (n_ctx = 512, 2 threads).
- Neural Text-to-Speech (Sherpa-ONNX + Piper VITS): Synthesizes 22.05 kHz PCM audio offline with a 120ms speaker warm-up lead-in and a 3-voice LRU RAM cache (caps VmRSS around ~2.1 GB).
- Face-to-Face Split UI: 22dp rounded dark cards (#161920 on #0D0F14), 180-degree rotated Guest panel, procedural Canvas flags (UK/US, ES, FR, DE, IT, PT/BR, AR, ZH), RTL Arabic layout, and RMS pulse halos.
- Settings, History & Telemetry Menu: Female/Male voice toggle, playback speed (0.85x / 1.0x / 1.15x), flag toggles, FLAG_SECURE screen privacy switch, volatile session history, and Markdown telemetry export.

## 2. Supported Languages & Dual-Gender Voices

- English (en): Female = en_GB-alba-medium.onnx | Male = en_GB-northern_english_male-medium.onnx
- Spanish (es): Female = es_ES-sharvard-medium.onnx (sid=1) | Male = es_ES-sharvard-medium.onnx (sid=0)
- French (fr): Female = fr_FR-siwis-medium.onnx | Male = fr_FR-tom-medium.onnx
- German (de): Female = de_DE-kerstin-low.onnx | Male = de_DE-thorsten-medium.onnx
- Italian (it): Female = it_IT-paola-medium.onnx | Male = it_IT-riccardo-x_low.onnx
- Portuguese (pt): pt_BR-faber-medium.onnx (single voice)
- Arabic (ar): ar_JO-kareem-medium.onnx (single voice)
- Mandarin (zh): zh_CN-huayan-medium.onnx (single voice)

## 3. Project File Structure & Key Files

- AndroidManifest.xml: Air-gapped permissions (RECORD_AUDIO only), portrait lock, launcher icons, and FileProvider for sharing .md telemetry reports.
- app/build.gradle.kts: Android SDK 35 config, NDK/CMake arm64-v8a build, and sherpa-onnx.aar dependency.
- app/src/main/cpp/CMakeLists.txt: Compiles llama.cpp (providing shared ggml) and whisper.cpp into libque_native.so with ARM64 NEON flags.
- app/src/main/cpp/que_jni.cpp: C++ JNI bridge exposing nativeLoadWhisper, nativeTranscribe, nativeLoadTranslator, and nativeTranslate.
- app/src/main/java/com/benchcroft/que/MainActivity.kt: Activity lifecycle, FLAG_KEEP_SCREEN_ON, split-screen Compose layout, and turn orchestration.
- app/src/main/java/com/benchcroft/que/engine/NativeBridge.kt: Kotlin external JNI declarations loading libque_native.so.
- app/src/main/java/com/benchcroft/que/engine/OfflineSttEngine.kt: 16 kHz AudioRecord capture, 1.8s VAD auto-stop, 300ms silence padding, and Whisper JNI invocation.
- app/src/main/java/com/benchcroft/que/engine/OfflineTranslateEngine.kt: Extracts translator.gguf on first boot and calls Gemma-3-1B JNI translation.
- app/src/main/java/com/benchcroft/que/engine/OfflineTtsEngine.kt: Unzips espeak-ng-data.zip, routes Female/Male Piper ONNX models, enforces 3-voice LRU eviction, and plays via AudioTrack.
- app/src/main/java/com/benchcroft/que/ui/UiComponents.kt: Procedural Canvas flags, localized native prompts, SpeakerCard, LanguageSelectorPill, and RMS MicActionButton.
- app/src/main/java/com/benchcroft/que/ui/MenuSheet.kt: Settings dialog (voice gender, speed, flag variants, FLAG_SECURE, volatile session history, open-source licenses, and Log .MD export).
- app/src/main/java/com/benchcroft/que/debug/DebugTelemetry.kt: Captures thermal throttling status, battery temp, VmRSS/Native heap RAM, SHA-256 model checksums, crash traces, and logcat.
- app/src/main/java/com/benchcroft/que/catalog/VoiceCatalog.kt: ISO language codes and English/native display names.
- app/src/main/java/com/benchcroft/que/router/HybridRouter.kt: Engine routing locked to 100% on-device execution.
- app/src/main/res/mipmap-*/: Adaptive/legacy launcher icons generated from que_icon.jpg.

## 4. Rehydrating a Fresh Clone

1. Clone ggml-org/whisper.cpp and ggml-org/llama.cpp into app/src/main/cpp/.
2. Place sherpa-onnx.aar (v1.12.20) into app/libs/.
3. Place ggml-base.bin, translator.gguf, and piper/ (.onnx, *_tokens.txt, espeak-ng-data.zip) into app/src/main/assets/models/.
4. Build with: ./gradlew assembleDebug

## 5. Copyright & Third-Party Notices

Copyright (c) 2026 Michael Hewson trading as Benchcroft. All rights reserved.

Bundled Open-Source Engines & Weights:
- whisper.cpp & llama.cpp: MIT License (ggml-org)
- Whisper Base Model (ggml-base.bin): MIT License (OpenAI)
- Gemma 3 1B IT Model (translator.gguf): Gemma Terms of Use (Google LLC — non-Google-service standalone weights)
- Sherpa-ONNX Runtime & Piper VITS Voices: Apache-2.0 / MIT License (k2-fsa / Rhasspy)

## 6. Privacy & Security Posture

- Air-Gapped Execution: INTERNET and ACCESS_NETWORK_STATE permissions are omitted from AndroidManifest.xml; no telemetry, analytics, or audio ever leaves the device.
- Volatile Session Memory: Audio PCM buffers and conversation history live strictly in process RAM and are wiped on Clear Session or app exit.
- Diagnostic Log Warning: Manually exporting Log .MD writes recent session transcripts to cache for sharing; omit log exports in sensitive environments.

## 7. Verified Hardware Baseline (Pixel 7 / Tensor G2)

- APK Size: ~1.72 GB (safely below Android's 2 GB standalone sideload ceiling)
- Peak Process Memory (VmRSS): ~2.15 GB with Whisper, Gemma-3-1B, and 3 LRU-cached Piper voices loaded
- Typical Turn Latency: Whisper STT ~2.8s | Gemma-3-1B Translation ~1.3s | Piper TTS ~250ms

---

## 6. Installation & Authenticity Verification

1. **Download:** Grab `Que-Offline-v0.27.0-release.apk` (~1.9 GB) from the [Releases](https://github.com) page.
2. **Verify Checksum:** Confirm the downloaded file matches the official SHA-256 hash before installing:
   - **APK SHA-256:** `5a4d45f60b9a4d7f3b5ad3bd8ea4dba562a0098601934cb38c87c4824b796078`
   - **Release Signing Key SHA-256:** `fc957e5e7bb0d98affe212a662080387efd6db9d32694deb2dafd36b9d0025f0`
3. **Sideload on Android:** Enable **Install unknown apps** for your file manager or LocalSend. Because Que is self-signed outside Google Play, Android Play Protect will show a standard *"Unverified app / Unknown developer"* prompt—tap **Install anyway** to proceed.

---

## 7. Disclaimer & Limitation of Liability

**Provided AS-IS Without Warranty:** Que uses compact on-device neural models (`whisper-base` and `Gemma-3-1B-IT`) that run 100% offline. While optimized for everyday conversational accuracy, automated translations may contain errors, omissions, or misinterpretations. **Que is not certified for medical, legal, financial, or life-safety emergency use**—always consult a qualified human interpreter in high-stakes situations.
