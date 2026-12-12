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

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `orin-nano` by the `nightly-tts-train.yml` playbook. The active replacement is `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary synthesis engine. It takes text input, converts it to phonemes via BERT features, then uses a two-stage model (GPT predicts mel spectrograms, SoVITS converts them to waveform audio). It performs **zero-shot voice cloning** — given a short reference clip, it mimics the speaker's timbre and cadence. It listens on port **9880** and exposes endpoints like `/tts` and `/set_gpt_weights` for hot-swapping model checkpoints.

### TTS Adapter Sidecar (orin-nano)

A FastAPI server (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- Normalizes "Great Sage" cadence (e.g., converts `"Notice."` → `"Notice,"` for natural phrasing).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, sampling params, speed factor).
- Hot-swaps GPT and SoVITS weights by calling the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints.
- Applies DSP post-processing (pitch, shimmer) from `raphael_dsp.json`.
- Streams WAV audio back to callers via `/v1/audio/speech`.

### Autonomous Voice Optimizer (orin-nano)

The nightly training loop (`autonomous_voice_optimizer.py`) orchestrates:

1. **Fine-tune** — runs `run_sage_finetune.py` to train on the 8 verified clips.
2. **Evaluate** — synthesizes 3 benchmark prompts, compares output MFCC profiles against a reference clip using cosine similarity.
3. **Promote** — if the candidate scores higher than the current best, copies weights to the active profile and backs up the previous checkpoint.
4. **Log** — appends results to `history.jsonl` and updates `state.json`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline executed inside the GPT-SoVITS repo:

1. Extract phonemes & BERT features from prepared WAVs.
2. Extract HuBERT content features.
3. Train the S2 GPT model (mel prediction).
4. Train the S2 Discriminator.
5. Train the S2 SoVITS decoder.

Each step uses pretrained models from `gsv-v2final-pretrained/` as initialization, then fine-tunes on the Great Sage dataset.

### Piper TTS Server (worker-01)

A lightweight fallback using ONNX Runtime on CPU. It uses the `en_US-amy-medium` Piper model with `espeak-ng` for phonemization. Custom DSP applies a +4% pitch lift and an 11ms harmonic shimmer (18% wet) to approximate the Great Sage character. Serves WAV over HTTP on a simple `ThreadingHTTPServer`.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, configures sudoers for passwordless systemctl |
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, sets system clock, restarts Piper service |

### Data Flow

```
[8 UVR vocal stems in /isolated]
        │
        ▼ ffmpeg trim/highpass/32kHz mono
[train_sage/wavs/sage_XXXX.wav]
        │
        ▼ run_sage_finetune.py (5 steps)
[custom_weights/raphael_sage_*.pth]
        │
        ▼ autonomous_voice_optimizer.py eval
[nightly_eval/cand_*.wav + history.jsonl]
        │
        ▼ promote if best score
[best_voice_profile.json] ──► tts_adapter_server.py hot-swap
```

### Port Map

- **orin-nano:9880** — GPT-SoVITS v2 inference API
- **orin-nano:8880** — TTS adapter sidecar (FastAPI, `/v1/audio/speech`)
- **worker-01:5000** (default) — Piper fallback HTTP server

### Key Integration Points

- The adapter reads `best_voice_profile.json` on every request, enabling zero-downtime weight promotion.
- The optimizer calls the backend at `127.0.0.1:9880` for evaluation synthesis.
- Sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allows the `maynard` user to restart TTS systemd units without a password — required for the nightly loop to reload services after promotion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| TTS | Text-to-Speech | The core capability — converting written text into spoken audio for the Great Sage voice. |
| STT | Speech-to-Text | The inverse pipeline; the homelab also runs Whisper for transcription (complementary service). |
| ONNX | Open Neural Network Exchange | A portable model format; Piper uses ONNX Runtime for CPU inference on worker-01. |
| DSP | Digital Signal Processing | Post-processing (pitch shift, shimmer, clipping) applied to raw TTS output for character tuning. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:29 AM EST.*
