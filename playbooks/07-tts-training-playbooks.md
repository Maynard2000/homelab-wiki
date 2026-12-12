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

### GPT-SoVITS v2 Engine (orin-nano, port `9880`)

The core synthesis engine. It takes text + a reference audio clip and produces speech that mimics the reference voice. It exposes a local HTTP API on port **9880** with endpoints like `/set_gpt_weights` and `/set_sovits_weights` for hot-swapping model checkpoints at runtime.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS engine. It:

- Normalizes "Great Sage" cadence (e.g., `"Notice." → "Notice,"`)
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- Hot-swaps GPT and SoVITS weights before each request if they changed
- Applies DSP from `raphael_dsp.json` (pitch, shimmer, speed)
- Streams audio chunks back to the caller via `/v1/audio/speech`

### Autonomous Voice Optimizer (orin-nano)

A nightly loop that:

1. Runs `run_sage_finetune.py` (5-step pipeline: phoneme extraction → BERT features → S2 training → S1 training → weight export)
2. Synthesizes benchmark prompts with the new checkpoint
3. Evaluates output quality using MFCC (Mel-Frequency Cepstral Coefficients) profile similarity against reference clips
4. Promotes the best checkpoint to `best_voice_profile.json` if it scores higher than the current best
5. Logs results to `history.jsonl` and updates `state.json`

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline using 8 verified Great Sage clips:

- **Step 1:** Extract phonemes & BERT features (Chinese-RoBERTa + HuBERT)
- **Step 2–3:** Train S2G (text-to-mel) and S2D (mel-to-audio) models
- **Step 4:** Train S1 (text-to-semantic-BERT) model
- **Step 5:** Export final weights to `/opt/gpt-sovits/custom_weights`

Uses pretrained models from `gsv-v2final-pretrained/` as initialization.

### Piper TTS Server (worker-01)

A lightweight fallback using ONNX Runtime on CPU. It:

- Uses `en_US-amy-medium.onnx` as the base voice
- Converts text → IPA phonemes via `espeak-ng`
- Applies Raphael DSP: +4% pitch lift, 11ms harmonic shimmer (18% wet)
- Synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Serves WAV over HTTP via `ThreadingHTTPServer`

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper service |
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, sets sudoers |

### Data Flow

1. **Training audio** → UVR-isolated stems in `/opt/raphael-tts-dataset/isolated/`
2. **Fine-tune** → `run_sage_finetune.py` processes clips via ffmpeg (highpass 80Hz, 32kHz mono PCM) → writes `train.list` → runs GPT-SoVITS pipeline
3. **Evaluation** → Optimizer calls GPT-SoVITS on `127.0.0.1:9880` with benchmark prompts, computes MFCC similarity
4. **Promotion** → Best weights path written to `best_voice_profile.json`
5. **Serving** → Adapter sidecar reads profile, syncs weights to backend, streams synthesized audio

### Key Ports

- **9880** — GPT-SoVITS engine (orin-nano, localhost only)
- **8880** — GPT-SoVITS WebUI (orin-nano)
- **8001** — STT service (faster-whisper, orin-nano)

### Sudoers

The `nightly-tts-train.yml` playbook grants `maynard` passwordless `systemctl` control for TTS services only via `/etc/sudoers.d/raphael-tts-train`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to the Great Sage voice |
| **STT** | Speech-to-Text | Companion service (faster-whisper) that completes the voice loop |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference |
| **DSP** | Digital Signal Processing | Pitch shifting, shimmer effects applied post-synthesis |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Audio feature vector used to evaluate voice quality similarity |
| **UVR** | Universal Voice Remover | Tool that isolates vocal stems from source audio for clean training data |
| **BERT** | Bidirectional Encoder

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:50 PM EST.*
