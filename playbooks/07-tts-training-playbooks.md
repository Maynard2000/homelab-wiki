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

### GPT-SoVITS v2 Engine (orin-nano)

The core synthesis engine. It performs zero-shot and few-shot voice cloning: given a short reference audio clip of the Great Sage voice, it can generate new speech in that timbre. It listens on **port 9880** and exposes endpoints for inference (`/tts`), weight hot-swap (`set_gpt_weights`, `set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A FastAPI server that sits in front of GPT-SoVITS and provides:

- **OpenAI-compatible endpoint** at `/v1/audio/speech` — accepts JSON with `input`, `voice`, `speed`, and `stream` fields.
- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.") into comma-separated phrasing for more natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and pushes updated GPT/SoVITS weights to the backend without restarting.
- **DSP pipeline** — applies pitch-lift, pre-emphasis, and multi-tap stereo comb filtering defined in `raphael_dsp.json`.

### Nightly Training Loop (`nightly_tts_trainer.py`)

An autonomous script that:

1. **Prepares training data** — trims silence, applies highpass filtering, resamples to 32 kHz mono via ffmpeg.
2. **Runs fine-tuning** — invokes `run_sage_finetune.py` which executes the 5-step GPT-SoVITS pipeline (phoneme extraction → BERT features → S2 GPT training → S2D discriminator → final checkpoint export).
3. **Evaluates candidates** — synthesizes 3 benchmark prompts, extracts MFCC profiles, and scores similarity against reference clips.
4. **Promotes best checkpoint** — if the candidate scores above threshold, copies weights to `custom_weights/` and updates `best_voice_profile.json`.
5. **Logs history** — appends results to `history.jsonl` and maintains `state.json` for idempotent re-runs.

### Fine-Tune Runner (`run_sage_finetune.py`)

Orchestrates the 5-stage GPT-SoVITS v2 fine-tune:

- **Step 1:** Extract phonemes & BERT features from the 8 training clips.
- **Step 2:** Extract HuBERT features for speaker embedding.
- **Step 3:** Train S2 GPT (text-to-mel) for 5 epochs.
- **Step 4:** Train S2D discriminator (mel-to-audio quality).
- **Step 5:** Export final `.pth` and `.ckpt` to `custom_weights/`.

All steps run on CUDA device 0, using pretrained models from `pretrained_models/gsv-v2final-pretrained/`.

### Piper TTS Server (worker-01)

A lightweight fallback using ONNX Runtime on CPU. It:

- Uses the `en_US-amy-medium` ONNX model with espeak-ng phonemization.
- Applies Raphael DSP: +4% pitch lift, 11ms harmonic shimmer (18% wet mix).
- Synthesizes with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Serves WAV over HTTP on a simple `ThreadingHTTPServer`.

---

## 3. How It's Deployed & Wired Together

### Deployment

| Method | Target | Details |
|--------|--------|---------|
| `deploy_tts.yml` (Ansible) | `worker-01` | Writes `server.py`, installs deps, restarts service |
| Manual/systemd | `orin-nano` | GPT-SoVITS + adapter run as systemd units |

The Ansible playbook (`deploy_tts.yml`) targets `worker-01` from the `homelab-iac` inventory, sets the system clock, writes the Piper server script, and restarts the service.

### Network & Data Flow

- **Primary path:** `ai-master` → `orin-nano:8880` (TTS adapter) → `orin-nano:9880` (GPT-SoVITS backend)
- **Fallback path:** `ai-master` → `worker-01` (Piper server)
- **Training loop:** Runs locally on `orin-nano`, reads from `/opt/raphael-tts-dataset/`, writes checkpoints to `/opt/gpt-sovits/custom_weights/`
- **Weight promotion:** The adapter reads `best_voice_profile.json` on each request and hot-swaps weights via the backend's `set_gpt_weights` / `set_sovits_weights` endpoints

### Key Ports

- **9880** — GPT-SoVITS inference API (orin-nano)
- **8880** — TTS adapter sidecar (orin-nano, OpenAI-compatible)
- **worker-01 Piper** — lightweight HTTP synthesis (fallback)

### Training Data Pipeline

```
isolated/ (UVR stems)
  → ffmpeg trim + highpass + resample
    → train_sage/wavs/ (32kHz mono PCM)
      → run_sage_finetune.py (5-step GPT-SoVITS)
        → custom_weights/ (promoted .pth/.ckpt)
          → best_voice_profile.json (read by adapter)
```

The 8 verified clips are sourced from anime dialogue matching the Great Sage character voice, isolated via UVR-MDX-NET-Inst_HQ_3 vocal separation, then cleaned and prepared for training.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:47 PM EST.*
