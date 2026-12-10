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

The core synthesis engine. It takes a reference audio clip of the Great Sage voice plus a text prompt and generates speech that mimics the timbre, cadence, and character of the original clips. It listens on port **9880** and exposes endpoints for weight hot-swapping (`set_gpt_weights`, `set_sovits_weights`) and streaming TTS inference.

### TTS Adapter Sidecar (`orin-nano`)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS engine. It:

- Normalizes "Sage cadence" — rewriting sentence-leading keywords like *Notice*, *Confirmed*, *Answer* into a consistent comma-separated pattern.
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, sampling params, speed factor).
- Hot-swaps GPT and SoVITS weights on the backend when the profile changes.
- Streams audio chunks back to the caller (default format: WAV).
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Training Loop (`nightly_tts_trainer.py`)

A cron-driven script that:

1. Trims and prepares the 8 verified Great Sage clips (highpass filter, silence removal, resample to 32 kHz mono).
2. Runs a 5-step fine-tune via `run_sage_finetune.py` (phoneme/BERT extraction → S2 data prep → GPT training → SoVITS training → weight export).
3. Synthesizes 3 benchmark prompts using the new checkpoint.
4. Evaluates output quality via MFCC profile similarity against a reference clip.
5. Promotes the checkpoint to `best_voice_profile.json` if the score improves; otherwise rolls back to the previous weights.

State is tracked in `state.json` and an append-only `history.jsonl` log.

### Piper Fallback Server (`worker-01`)

Deployed via `deploy_tts.yml` (Ansible playbook targeting `worker-01`). Runs a lightweight ONNX-based TTS server using the `en_US-amy-medium` Piper model with CPU inference. It applies custom DSP:

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** (18% wet delay mix) for subtle richness.
- Inference scales tuned for deadpan delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

This serves as the fallback when orin-nano is unavailable or overloaded.

---

## 3. How It Is Deployed & Wired Together

### Deployment

| Method | Target | What It Does |
|--------|--------|--------------|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, installs deps, restarts Piper service |
| `run_sage_finetune.py` | `orin-nano` | Full 5-step fine-tune from isolated clips |
| `nightly_tts_trainer.py` | `orin-nano` | Orchestrates train → eval → promote cycle |

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal stems (8 clips, IDs 0008–0161).
2. **Training prep** copies clips to `train_sage/wavs/`, applies ffmpeg filters, and writes `train.list` with transcript metadata.
3. **Fine-tune** runs GPT-SoVITS S2 pipeline using pretrained models (`gsv-v2final-pretrained`), BERT (`chinese-roberta-wwm-ext-large`), and HuBERT (`chinese-hubert-base`) on CUDA device 0.
4. **Evaluation** synthesizes benchmark prompts via the backend on `127.0.0.1:9880`, computes MFCC cosine similarity against a reference clip.
5. **Promotion** writes the winning checkpoint path into `best_voice_profile.json`, which the adapter sidecar reads on each request.
6. **Inference path**: `ai-master` → `orin-nano:8880` (adapter) → `127.0.0.1:9880` (GPT-SoVITS backend) → streamed WAV response.

### Key Ports

- **9880** — GPT-SoVITS v2 raw engine (orin-nano, localhost only)
- **8880** — TTS adapter sidecar (orin-nano, external-facing)
- **Piper server** — worker-01 (port configured in `server.py`, serves `/health` and synthesis)

### Host Naming

Per recent commit `da25942`, the worker node formerly named `pi4-worker-01` has been renamed to **`worker-01`** across telemetry metadata, triage scripts, and the homelab-iac inventory. All playbooks and references now target `worker-01`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:34 AM EST.*
