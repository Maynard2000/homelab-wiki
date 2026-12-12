# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. An autonomous nightly training loop fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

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

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `orin-nano` by the `nightly-tts-train.yml` playbook. Its functionality is superseded by `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary speech engine. It takes a short reference audio clip of the Great Sage voice and clones its timbre, cadence, and tonal character to synthesize arbitrary new text. It runs on port **9880** and exposes endpoints for inference (`/tts`), weight hot-swap (`/set_gpt_weights`, `/set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application at `/opt/raphael-multimodal/tts` that sits in front of GPT-SoVITS. It:

- Normalizes "Great Sage" cadence (e.g., converting `"Notice. text"` → `"Notice, text"`).
- Loads a voice profile from `best_voice_profile.json` (reference audio, sampling params, speed factor).
- Hot-swaps GPT and SoVITS weights on the backend when the profile changes.
- Streams audio chunks back to callers for low-latency playback.
- Applies DSP from `raphael_dsp.json` (pitch, shimmer, speed).

### Autonomous Voice Optimizer (orin-nano)

The nightly training brain. It:

1. Runs `run_sage_finetune.py` to produce a new checkpoint.
2. Synthesizes benchmark prompts with the candidate model.
3. Evaluates output quality using MFCC (Mel-Frequency Cepstral Coefficients) similarity against verified reference clips.
4. Promotes the best checkpoint to production weights or rolls back.
5. Logs results to `history.jsonl` and updates `state.json`.

### Fine-Tune Runner — `run_sage_finetune.py` (orin-nano)

A 5-step pipeline that:

1. Prepares WAV clips (highpass filter, resample to 32 kHz mono).
2. Extracts phonemes and BERT features using Chinese-RoBERTa and HuBERT pretrained models.
3. Trains the S2 (semantic-to-mel) GPT and D (discriminator) modules.
4. Trains S1 (text-to-BERT) alignment.
5. Saves final `.pth` / `.ckpt` weights to `/opt/gpt-sovits/custom_weights`.

### Piper TTS Server (worker-01)

A lightweight fallback using ONNX Runtime on CPU. It uses the `en_US-amy-medium` model with `espeak-ng` for phonemization. Custom DSP applies a +4% pitch lift and an 11 ms harmonic shimmer effect. Serves WAV over a simple HTTP server.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, sets sudoers |

### Port Map

- **9880** — GPT-SoVITS v2 inference API (orin-nano, localhost)
- **8880** — GPT-SoVITS WebUI / API (orin-nano)
- **8001** — TTS adapter sidecar (orin-nano, FastAPI)
- **Piper** — worker-01 HTTP server (port configured in `server.py`)

### Data Flow

```
Caller → TTS Adapter (:8001) → GPT-SoVITS (:9880) → WAV stream
                                      ↑
                     Weight hot-swap via /set_*_weights
                                      ↑
         Autonomous Optimizer (nightly cron) → finetune → eval → promote
```

### Sudoers & Permissions

The `nightly-tts-train.yml` playbook writes `/etc/sudoers.d/raphael-tts-train` granting the `maynard` user passwordless `systemctl` control scoped to TTS services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into the Great Sage's voice |
| **STT** | Speech-to-Text | The inverse pipeline; paired with TTS for full voice I/O |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper on worker-01 for CPU inference |
| **DSP** | Digital Signal Processing | Pitch shifting, shimmer, and speed adjustments applied post-synthesis |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Feature vector used to evaluate voice similarity between candidate and reference audio |
| **BERT** | Bidirectional Encoder Representations from Transformers | Pretrained language model used by GPT-SoVITS for semantic text encoding |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU platform; required for GPT-SoVITS training on orin-nano |
| **UVR** | Universal Voice Remover | Tool used to isolate vocal stems from source audio for clean training data |
| **WAV** | Waveform Audio File Format | Uncompressed audio format used throughout the pipeline |
| **PCM** | Pulse-Code Modulation | Raw audio sample encoding (16-bit signed integers in this pipeline) |
| **IaC** | Infrastructure as Code | Ansible playbooks that deploy and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:39 PM EST.*
