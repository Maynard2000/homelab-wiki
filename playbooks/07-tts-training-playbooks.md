# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two primary machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|-----------|-------------|----------------|---------|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Nightly training script | `orin-nano` | `nightly_tts_trainer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 Engine (`orin-nano`)

The core synthesis engine. GPT-SoVITS is a two-stage model: a **GPT stage** predicts phoneme-level tokens from text, and a **SoVITS stage** converts those tokens into a waveform. It supports zero-shot voice cloning from a short reference clip. The engine listens on **port 9880** and exposes endpoints like `/tts`, `/set_gpt_weights`, and `/set_sovits_weights` for runtime weight swapping.

### TTS Adapter Sidecar (`orin-nano`)

A FastAPI server (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- Normalizes "Great Sage" cadence (e.g., converts `"Notice."` → `"Notice,"` for natural prosody).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, sampling params, speed factor).
- Hot-swaps GPT and SoVITS weights by calling the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints when the profile changes.
- Streams audio chunks back to callers via `/v1/audio/speech`.
- Applies DSP from `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

### Nightly Training Loop (`orin-nano`)

The `nightly_tts_trainer.py` script runs a full autonomous cycle:

1. **Prepare** — Trims and resamples 8 verified Great Sage clips (IDs 0008–0161) from the isolated UVR stems to 32 kHz mono PCM.
2. **Fine-tune** — Invokes `run_sage_finetune.py`, which executes a 5-step GPT-SoVITS v2 pipeline: phoneme/BERT extraction → S2 data prep → S2 GPT training → S2 D training → S1 BERT training.
3. **Evaluate** — Synthesizes 3 benchmark prompts, extracts MFCC profiles from both reference and candidate WAVs, and computes cosine similarity.
4. **Promote** — If the candidate scores above the current best, copies new weights to `custom_weights/` and backs up the previous best to `backup_prev/`.
5. **Log** — Appends results to `history.jsonl` and updates `state.json`.

### Fine-Tune Runner (`run_sage_finetune.py`)

Orchestrates the 5 GPT-SoVITS training steps using pretrained models (s2G2333k, s2D2333k, s1bert25hz) plus Chinese-RoBERTa and HuBERT feature extractors. All runs use `CUDA_VISIBLE_DEVICES=0` on the Orin Nano's GPU.

### Piper TTS Server (`worker-01`)

A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU). It applies custom DSP:

- **+4% pitch lift** for a crystalline tone.
- **11 ms harmonic shimmer** (18% wet delay mix) for the "Voice of the World" effect.
- Tuned synthesis scales: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.

Text is phonemized via `espeak-ng` IPA output, mapped through the model's phoneme ID map, then fed to the ONNX session.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer, sets sudoers |

The `nightly-tts-train.yml` playbook:
- Removes the deprecated `nightly_tts_trainer.py` from the train directory.
- Deploys `autonomous_voice_optimizer.py` (the current training orchestrator).
- Configures passwordless `systemctl` for the `maynard` user scoped to TTS services only via `/etc/sudoers.d/raphael-tts-train`.

### Port & Data Flow Summary

- **orin-nano:9880** — GPT-SoVITS inference API (raw engine).
- **orin-nano (adapter)** — FastAPI sidecar proxies `/v1/audio/speech` → backend 9880.
- **worker-01** — Piper HTTP server (fallback, lightweight).
- **Training data path**: `isolated/` → ffmpeg trim → `train_sage/wavs/` → `train.list` → GPT-SoVITS pipeline → `custom_weights/`.
- **Eval path**: benchmark prompts → 9880 synthesis → MFCC cosine similarity → promote or discard.

### Key File Paths

- Voice profile: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- DSP config: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- Training list: `/opt/raphael-tts-dataset/train_sage/train.list`
- Experiment logs: `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting text to the Great Sage voice |
| **STT** | Speech-to-Text | The inverse pipeline; shares audio infrastructure |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:58 AM EST.*
