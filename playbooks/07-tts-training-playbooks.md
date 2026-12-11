# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two primary machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. An autonomous nightly training loop fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Autonomous voice optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `orin-nano` by the `nightly-tts-train.yml` playbook and replaced by `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 Engine (orin-nano, port 9880)

The core synthesis engine. GPT-SoVITS is a two-stage model: a GPT-style transformer predicts phoneme-level tokens from text, then a SoVITS (VITS-based) decoder converts those tokens into a waveform. It performs **zero-shot voice cloning** — you give it a short reference clip and it mimics the speaker's timbre, cadence, and accent. The engine listens on `127.0.0.1:9880` and exposes endpoints like `/set_gpt_weights` and `/set_sovits_weights` for hot-swapping model checkpoints at runtime.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** at `POST /v1/audio/speech` so any OpenAI SDK client can call it.
- **Cadence normalization** — rewrites "Great Sage" catchphrases (e.g., *"Notice."* → *"Notice,"*) for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's weight-set endpoints when the profile changes.
- **Streaming** — chunks 4 KB at a time from the backend for low-latency playback.
- **Speed factor** — applies a default 1.06× speed-up via the `speed_factor` profile field.

### Piper TTS Fallback (worker-01)

A lightweight, CPU-only TTS server using the **Piper** ONNX model (`en_US-amy-medium.onnx`). It uses `espeak-ng` for phonemization and `onnxruntime` with `CPUExecutionProvider`. Custom DSP is baked in:

- **+4% pitch lift** for a youthful, crystalline tone.
- **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo.
- **Tuned scales**: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

This serves as the fallback when orin-nano is unavailable.

### Autonomous Voice Optimizer (orin-nano)

Replaces the old `nightly_tts_trainer.py`. Deployed by the `nightly-tts-train.yml` Ansible playbook. Runs the nightly fine-tune → evaluate → promote cycle autonomously.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline that:

1. **Prepares WAVs** — copies UVR-isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies an 80 Hz highpass filter, resamples to 32 kHz mono, and writes a `train.list` manifest.
2. **Extracts phonemes & BERT features** — uses Chinese-RoBERTa-wwm-ext-large for text encoding and HuBERT for audio features.
3. **Fine-tunes S2G** (the GPT token predictor) using pretrained `s2G2333k.pth`.
4. **Fine-tunes S2D** (the VITS decoder) using pretrained `s2D2333k.pth`.
5. **Copies best weights** to `/opt/gpt-sovits/custom_weights/`.

All steps run on CUDA device 0 via the GPT-SoVITS venv.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Action |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py` with Piper + DSP, restarts service |
| `nightly-tts-train.yml` | `orin-nano` | Removes old trainer, deploys `autonomous_voice_optimizer.py`, sets sudoers |

The `nightly-tts-train.yml` playbook also configures **passwordless sudo** for user `maynard` to control TTS systemd units only (via `/etc/sudoers.d/raphael-tts-train`).

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal stems (named `raphael_{clipID}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).
2. **Training clips** are trimmed, filtered, and resampled into `/opt/raphael-tts-dataset/train_sage/wavs/` as `sage_{clipID}.wav` (32 kHz, mono, PCM S16LE).
3. **Fine-tuning** produces new `.pth`/`.ckpt` weights in `/opt/gpt-sovits/custom_weights/`.
4. **Evaluation** synthesizes 3 benchmark prompts, computes **MFCC profiles** (20 coefficients, mean + std, L2-normalized) via `librosa`, and compares against reference clips. Results are logged to `state.json` and `history.jsonl`.
5. **Promotion** — the best checkpoint is written to `best_voice_profile.json`, which the TTS adapter reads on each request.

### Port Map

- **9880** — GPT-SoVITS v2 inference API (orin-nano, localhost only)
-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:42 AM EST.*
