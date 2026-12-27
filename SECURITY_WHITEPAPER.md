# Que Security Architecture Whitepaper
**Version 1.0 • December 2026 • Applies to Que Offline (`v0.38.6` / `arm64-v8a`)**
**Author:** Benchcroft Security Engineering

---

## Executive Summary
Cloud-based speech-to-speech translation tools require users to transmit raw voice biometrics, conversational transcripts, and device metadata across external networks to third-party inference servers. Que eliminates network-level data exfiltration by design. Built as a self-contained Android ARM64 application (`com.benchcroft.que`), Que executes automatic speech recognition (`whisper.cpp`), neural machine translation (`onnxruntime-android` + built-in `Meta NLLB-200-600M INT8`, plus optional `llama.cpp` GGUF plugins), and neural speech synthesis (`Sherpa-ONNX` + `Piper` VITS) entirely inside local device memory. By omitting all network permissions from `AndroidManifest.xml`, Que relies on the Android operating system kernel-enforced permission sandbox—rather than vendor privacy promises—to guarantee that spoken audio and translated text never leave the handset.

---

## 1. Threat Model & Trust Boundaries
* **Raw Voice Audio (PCM):** 16 kHz mono microphone input zeroized in C++ and Kotlin RAM immediately after transcription.
* **Conversational Transcripts:** Ephemeral session state held strictly in volatile RAM (`android:allowBackup="false"`).
* **Bundled Model Weights:** `ggml-base.bin` (148 MB), `nllb/` ONNX weights (1.15 GB), and `Piper` `.onnx` models (~1.8 GB APK) verified via signed APK `mmap` and pre-load SHA-256 checksums (`ModelIntegrity.kt`).

---

## 2. Provable Air-Gapped Execution
1. **Zero Network Permissions:** `AndroidManifest.xml` declares only `android.permission.RECORD_AUDIO`. Both `INTERNET` and `ACCESS_NETWORK_STATE` are completely omitted, blocking `AF_INET`/`AF_INET6` socket creation at the Linux kernel level.
2. **Strict Cleartext Traffic Prohibition:** `res/xml/network_security_config.xml` enforces `<base-config cleartextTrafficPermitted="false" />` with zero domain exceptions.
3. **Zero Third-Party Cloud Dependencies:** No bindings to `com.google.android.tts`, Google Play Services, or telemetry SDKs.

---

## 3. Data Lifecycle, Cryptographic Integrity & Display Hardening
* **Immediate PCM Zeroization:** Captured 16 kHz mono audio buffers are never written to flash storage and are overwritten with zeros (`0x00`) immediately after inference.
* **Pre-Load SHA-256 Verification (`ModelIntegrity.kt`):** Extracted model assets are verified against 64-character SHA-256 sidecar digests before native C++ deserialization; any mismatch triggers automatic deletion and re-extraction from the signed APK.
* **Prompt Isolation & Redacted Logs (`DebugTelemetry.kt`):** Spoken input is wrapped in `<source_text>` delimiters, diagnostic logs redact transcripts (`[REDACTED len=N]`), crash disk dumps are disabled, and users can enable `FLAG_SECURE` to block screenshots and screen recording.
* **Release Binary Hardening:** Built with `isDebuggable = false`, `isMinifyEnabled = true` (R8), and `-O3 -DNDEBUG` native C++ flags.
* **Anti-Hallucination & Silence Guardrails (`v0.38.6`):** Rejects low-energy silence captures (`peakRms < 350`) before STT, disables Whisper temperature fallback (`temperature_inc = 0.0f`, `no_speech_thold = 0.50f`, `entropy_thold = 2.20f`), and applies a `1.2f` repetition penalty with 3-gram loop breaking in NLLB-200 decoding.

---

## 4. Independent Verification Guide
```bash
sha256sum Que-Offline-v0.38.6-release.apk
# Expected: 243af10973b4fe28d74ee4b5252267b637ac6cddf6f2730b7318edc87a547c59
apksigner verify --print-certs Que-Offline-v0.38.6-release.apk
# Expected Signer SHA-256: fc957e5e7bb0d98affe212a662080387efd6db9d32694deb2dafd36b9d0025f0
apkanalyzer manifest permissions Que-Offline-v0.38.6-release.apk
# Expected: android.permission.RECORD_AUDIO (only)
```

---

## 5. Disclaimer of Warranties, Prohibited High-Risk Uses & Limitation of Liability
**NO WARRANTY ("AS-IS"):** Que is provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, accuracy, reliability, or non-infringement. You assume the entire risk as to the quality, accuracy, and performance of the software and its outputs.

**NOT FOR MEDICAL, LEGAL, FINANCIAL, OR EMERGENCY USE:** Que relies on compact, probabilistic on-device neural models (`whisper.cpp` and `Meta NLLB-200-600M`) that can hallucinate, omit words, or mistranslate meaning. **Que is strictly for general, informal conversational use. It is NOT certified, validated, or intended for use in medical diagnosis or treatment, legal proceedings or advice, financial transactions, law enforcement, aviation, or life-safety emergency situations.** Nothing produced by Que constitutes professional medical, legal, or financial advice. Always engage a qualified, certified human interpreter for high-stakes or professional communications.

**LIMITATION OF LIABILITY:** To the maximum extent permitted by applicable law, in no event shall Benchcroft, nor any contributors, be liable for any direct, indirect, incidental, special, consequential, or exemplary damages (including personal injury, loss of liberty, financial loss, data loss, or reliance on inaccurate translations) arising out of or in connection with the use or inability to use Que, even if advised of the possibility of such damages. *(Nothing in this notice excludes or limits liability where it would be unlawful to do so under applicable law, such as death or personal injury caused by proven negligence or fraud.)*
