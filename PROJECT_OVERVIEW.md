# Que — Project Overview, Security Posture & Market Positioning

## Mission & Vision
Que was built in response to constant data harvesting and surveillance across cloud AI services. The future of AI belongs on-device: **air-gapped, sovereign, independent, and privacy-first.**

## 1. Project Rundown

Que is a 100% air-gapped, offline speech-to-speech translator for Android ARM64 that runs speech recognition, neural translation, and multi-gender voice synthesis entirely on-device with zero internet permissions or cloud dependencies.

It turns an Android phone into a standalone, face-to-face interpreter across 8 major world languages: English, Spanish, French, German, Italian, Portuguese, Arabic, and Mandarin. Two people sit across from each other with the phone between them—the top panel is rotated 180 degrees for the guest, and the bottom panel sits upright (0 degrees) for the host.

- Native C++ Inference Stack: Combines whisper.cpp (ARM64 NEON Beam-2 STT), llama.cpp running Gemma-3-1B-IT (contextual neural translation), and Sherpa-ONNX running Piper VITS models (22.05 kHz neural voice output with Female and Male voice options).
- Hands-Free Conversation Flow: Features automatic silence detection (1.8-second VAD stop), 300 ms audio padding so first and last syllables never clip, script-aware RTL Arabic typography, procedural dark-mode flags, and a 3-voice LRU RAM cache that keeps memory stable on mid-to-flagship phones.
- Single Self-Contained APK: All weights (~1.72 GB total) are bundled directly inside the APK—no account sign-up, no model downloads on first launch, and no background services.

## 2. Target Audience (Who It Is Built For)

- International Travelers & Off-Grid Adventurers: Works in subway tunnels, remote mountain regions, flights, and countries with expensive roaming or restrictive firewalls.
- Healthcare, Legal & Social Workers: Enables confidential intake interviews, triage, and client consultations without sending sensitive patient or legal audio to third-party cloud APIs.
- Journalists, NGOs & Field Researchers: Protects source confidentiality in regions with state surveillance or unreliable cellular infrastructure.
- Privacy-Conscious Everyday Users & De-Googled Android Communities (GrapheneOS / CalyxOS): Designed for users who run hardened Android devices without Google Play Services or cloud speech engines.

## 3. Key Security & Privacy Features

- Provable Air-Gapped Architecture (AndroidManifest.xml): Both INTERNET and ACCESS_NETWORK_STATE permissions are completely omitted—Android's OS permission model physically prevents the app from opening a network socket, verifiable directly in App Info -> Permissions.
- Zero Google or Big-Tech Runtime Dependencies: Does not bind to com.google.android.tts, Google Speech Services, or cloud telemetry SDKs.
- Volatile RAM-Only Session Storage: Captured microphone PCM buffers and conversation history live strictly in volatile process RAM and are wiped immediately via Clear Session or upon closing the app (android:allowBackup="false" also blocks cloud/ADB backups).
- Shoulder-Surfing Protection (FLAG_SECURE): Includes an in-menu window privacy toggle that blocks screenshots, screen recording, and recent-apps thumbnail previews.
- SHA-256 Weight Integrity Verification: Built-in diagnostics verify model file checksums locally so users can audit the exact binaries running on their device.

## 4. Marketing & Positioning Strategy

Core Positioning Statement:
"The offline interpreter that physically cannot spy on you—zero internet permissions, zero cloud, zero subscriptions."

Key Messaging Pillars:
1. "Check the Permissions" Proof: Encourage users to open Android App Info and see no network permissions requested—tangible proof that conversations never leave the phone.
2. "Works Where Signal Dies": Highlight airplane-mode, subway, rural travel, and disaster-response reliability where cloud translators fail.
3. "Face-to-Face Ergonomics": Showcase the split 180-degree dual-mic design with procedural country flags and Female/Male neural voices—built for real human eye contact rather than passing a phone back and forth.

Primary Distribution Channels:
- F-Droid / IzzyOnDroid & GitHub Releases: Ideal audiences for open-source, reproducible, de-Googled Android apps (GrapheneOS and CalyxOS communities actively seek verified offline tools).
- Direct Sideload / Privacy & Travel Communities: Emphasize one-file installation with no accounts, no tracking, and lifetime offline use.
