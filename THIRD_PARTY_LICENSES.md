# Third-Party Software & AI Model Licenses

Que bundles open-source native libraries and pre-trained AI model weights for 100% offline execution. Their respective copyright notices and license terms apply:

## 1. whisper.cpp & llama.cpp (MIT License)
Copyright (c) 2023-2026 The ggml authors (Georgi Gerganov et al.)
Licensed under the MIT License.

## 2. OpenAI Whisper Base Weights — ggml-base.bin (MIT License)
Copyright (c) 2022 OpenAI
Licensed under the MIT License.

## 3. Optional GGUF LLM Weights — .que-model Plugins (Gemma Terms of Use / Hunyuan License)
Gemma is provided under and subject to the Gemma Terms of Use found at gemma.ai/resources/terms.
- Users and redistributors must comply with the Gemma Prohibited Use Policy.
- Weights are quantized to Q4_K_M GGUF format for on-device llama.cpp execution.

## 4. Sherpa-ONNX Runtime (Apache License 2.0)
Copyright (c) 2022-2026 Xiaomi Corporation / k2-fsa contributors
Licensed under the Apache License, Version 2.0.

## 5. Piper VITS Voice Models & eSpeak-NG Data (MIT / GPL-3.0 Data)
- Piper ONNX acoustic models: Copyright (c) Rhasspy / Open Home Foundation (MIT License).
- eSpeak-NG phoneme dictionary data (espeak-ng-data.zip): Copyright (c) Jonathan Duddington & eSpeak-NG contributors (GPL-3.0-or-later).

### Upstream Source Availability (GPL-3.0 Data Compliance)
- eSpeak NG source code & phoneme dictionary sources: https://github.com/espeak-ng/espeak-ng
- Piper phonemize integration source: https://github.com/rhasspy/piper-phonemize

### Core & Modular Engines (v0.38.6)
- **Tencent HY-MT1.5-1.8B (`translator.gguf`):** Tencent Hunyuan Community License
- **Meta NLLB-200-distilled-600M (`nllb-200-600m.que-model`):** CC-BY-NC-4.0 (Meta AI)
- **ONNX Runtime Android (`onnxruntime-android`):** MIT License (Microsoft)
