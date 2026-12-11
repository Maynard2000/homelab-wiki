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

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `train_sage/` by the `nightly-tts-train.yml` playbook and replaced by `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 Engine (`orin-nano`, port `9880`)

The core synthesis engine. It takes text + a reference audio clip and produces speech that mimics the reference speaker's voice. It runs a web UI/API on port **9880** and exposes endpoints like `/set_gpt_weights` and `/set_sovits_weights` for hot-swapping model checkpoints without restarting.

### TTS Adapter Sidecar (`orin-nano`)

A FastAPI application (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- Normalizes "Great Sage" cadence (e.g., converts `"Notice. text"` → `"Notice, text"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, sampling params, speed factor).
- Hot-syncs GPT and SoVITS weights to the backend when the profile changes.
- Streams audio chunks back to the caller for low-latency playback.
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Autonomous Voice Optimizer (`orin-nano`)

A nightly script that:

1. Runs a 5-step fine-tune (`run_sage_finetune.py`) on the 8 verified clips.
2. Synthesizes benchmark prompts with the new checkpoint.
3. Evaluates output quality using MFCC (Mel-Frequency Cepstral Coefficients) similarity against reference clips.
4. Promotes the best checkpoint to `best_voice_profile.json` or rolls back.

### Fine-Tune Runner (`run_sage_finetune.py`)

Orchestrates the GPT-SoVITS v2 training pipeline in 5 phases:

1. **Extract phonemes & BERT features** — tokenizes text, extracts HuBERT embeddings.
2. **S2 data preparation** — formats audio/text pairs for the semantic stage.
3. **S2G training** — trains the GPT-style text-to-semantic-token model.
4. **S2D training** — trains the duration predictor.
5. **Weight export** — copies final `.pth` files to `custom_weights/`.

### Piper TTS Server (`worker-01`)

A lightweight fallback using the `en_US-amy-medium` ONNX model. It applies custom DSP (4% pitch lift + 11ms harmonic shimmer) for a "crystalline" tone. Serves WAV via a simple HTTP server. Used when orin-nano is unavailable or for low-priority synthesis.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, sets sudoers |
| `deploy_tts.yml` | `worker-01` | Writes Piper server with DSP tuning, restarts service |

### Data Flow

```
[User/Agent] → TTS Adapter (orin-nano)
                    ↓ (port 9880)
              GPT-SoVITS v2 Engine
                    ↓
              WAV stream → caller

[Fallback] → Piper Server (worker-01)
                    ↓
              ONNX inference → WAV
```

### Key Ports

- **9880** — GPT-SoVITS v2 API on `orin-nano`
- **worker-01 Piper** — lightweight HTTP synthesis (port configured in server.py)

### Sudoers & Permissions

The `nightly-tts-train.yml` playbook grants `maynard` passwordless `systemctl` control for TTS-specific services only via `/etc/sudoers.d/raphael-tts-train`.

### Training Data Pipeline

1. Source audio lives in `/opt/raphael-tts-dataset/isolated/` (UVR-separated vocals).
2. `run_sage_finetune.py` applies ffmpeg highpass filter at 80Hz, resamples to 32kHz mono PCM.
3. Writes a `train.list` file mapping WAV paths → experiment name → language → transcript text.
4. GPT-SoVITS consumes this list for training.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio in the Great Sage voice. |
| **STT** | Speech-to-Text | The inverse pipeline (covered in a separate wiki page); together they enable full voice interaction. |
| **ONNX** | Open Neural Network Exchange | An open format for ML models; Piper uses ONNX for fast CPU inference on worker-01. |
| **DSP** | Digital Signal Processing | Post-processing (pitch shift, shimmer, clipping) applied to raw TTS output for character tuning. |
| **MFCC** | Mel-Frequency Cepstral Coefficients | A compact audio feature representation used to evaluate how similar synthesized speech sounds to the reference voice. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; the orin-nano venv is built with CUDA support for GPU-accelerated training. |
| **UVR** | Universal Voice Remover | Tool used to separate vocals from background music/noise in source audio clips. |
| **BERT** | Bidirectional Encoder Representations from Transformers | A language model used by

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:14 PM EST.*
