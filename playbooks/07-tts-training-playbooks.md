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

### GPT-SoVITS v2 Engine (orin-nano, port 9880)

The core synthesis engine. It takes text, a reference audio clip (the "Great Sage" voice), and generation parameters, then produces a WAV that sounds like the target voice. It exposes a local HTTP API on port **9880** with endpoints for synthesis and weight hot-swapping (`set_gpt_weights`, `set_sovits_weights`).

### TTS Adapter Sidecar (orin-nano, FastAPI)

A FastAPI proxy at `/opt/raphael-multimodal/tts` that sits in front of the GPT-SoVITS engine. It:

- **Normalizes cadence** — rewrites "Notice." → "Notice," to enforce the Great Sage's comma-pause speech pattern.
- **Hot-swaps weights** — reads `best_voice_profile.json` and calls the backend's weight endpoints when a new checkpoint is promoted.
- **Applies DSP** — loads `raphael_dsp.json` for pitch/speed post-processing.
- **Streams audio** — chunks 4096-byte responses for low-latency playback.
- **Exposes `/health`** — reports active weights, voice profile, and engine status.

### Piper TTS Fallback (worker-01)

A lightweight ONNX-based server using the `en_US-amy-medium` model. It runs on CPU only and applies custom "Raphael DSP":

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" effect.
- **Deadpan tuning** — `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.

This serves as the fallback when orin-nano is unavailable.

### Autonomous Voice Optimizer (orin-nano)

The nightly training loop (`autonomous_voice_optimizer.py`) that:

1. Runs the 5-step fine-tune pipeline via `run_sage_finetune.py`.
2. Synthesizes benchmark prompts using the new checkpoint.
3. Evaluates output quality via MFCC (Mel-frequency cepstral coefficients) profile comparison against reference clips.
4. Promotes the best checkpoint to `best_voice_profile.json` or rolls back.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline that orchestrates GPT-SoVITS training:

1. **Extract phonemes & BERT features** — processes 8 verified clips through Chinese-RoBERTa and HuBERT.
2. **Prepare training list** — generates `train.list` with clip paths, speaker name, language, and transcript text.
3. **Fine-tune S1 (text→semantic)** — trains the BERT-based text encoder.
4. **Fine-tune S2 (semantic→mel)** — trains the VITS-based acoustic model.
5. **Export weights** — copies final `.pth`/`.ckpt` to `custom_weights/`.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer, removes deprecated trainer, sets sudoers |

The `nightly-tts-train.yml` playbook also configures passwordless `systemctl` for the `maynard` user scoped to TTS services only (via `/etc/sudoers.d/raphael-tts-train`).

### Data Flow

```
Training clips (isolated/) → ffmpeg trim → train_sage/wavs/
    → run_sage_finetune.py → custom_weights/*.pth
    → nightly eval → state.json / history.jsonl
    → best_voice_profile.json (promoted)
    → TTS adapter reads profile → hot-swaps GPT-SoVITS backend
```

### Key Ports

- **9880** — GPT-SoVITS v2 engine (orin-nano, localhost only)
- **TTS adapter** — FastAPI sidecar (port configured via systemd, proxies to 9880)
- **Piper** — worker-01 fallback (HTTP server, port set in `server.py`)

### Training Dataset

Eight verified clips from the anime source material, isolated via UVR-MDX-NET (vocal separation), trimmed with ffmpeg (highpass 80 Hz, silence removal), resampled to 32 kHz mono PCM. Each clip has a verified transcript used as the prompt text during inference.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to the Great Sage's voice |
| **STT** | Speech-to-Text | The inverse pipeline (faster-whisper) that feeds the voice assistant |
| **DSP** | Digital Signal Processing | Pitch shifting, shimmer effects, and cadence normalization applied post-synthesis |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference on worker-01 |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio feature vectors used to evaluate voice similarity between candidate and reference clips |
| **BERT**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:45 PM EST.*
