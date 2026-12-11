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

The primary speech engine. GPT-SoVITS is a two-stage model: a GPT-style transformer predicts mel-spectrogram tokens from text, and a SoVITS (VITS-based) vocoder converts those tokens into waveform audio. It supports **zero-shot voice cloning** — you give it a short reference clip and it mimics the speaker's timbre. The engine listens on **port 9880** and exposes REST endpoints for synthesis and weight hot-swapping.

### TTS Adapter Sidecar (orin-nano)

A FastAPI app (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS API. It adds:

- **Cadence normalization** — rewrites "Notice." → "Notice," to match the Great Sage's speech rhythm.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls `set_gpt_weights` / `set_sovits_weights` on the backend when new checkpoints are promoted.
- **DSP tuning** — applies speed factor (default 1.06×) and references a DSP profile at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.
- **Streaming** — chunks 4096-byte WAV fragments back to the caller for low-latency playback.

### Piper TTS Server (worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model. It runs as a `ThreadingHTTPServer` on CPU. The pipeline:

1. **espeak-ng** converts text → IPA phonemes.
2. Phoneme IDs are fed to the ONNX runtime session.
3. Custom **Raphael DSP** is applied: +4% pitch lift (youthful tone) and an 11 ms harmonic shimmer at 18% wet mix.
4. Output scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

### Autonomous Voice Optimizer (orin-nano)

The nightly training loop (`autonomous_voice_optimizer.py`) orchestrates:

1. **Fine-tune** — runs `run_sage_finetune.py` (5-step pipeline: phoneme/BERT extraction → S2 data prep → S2 GPT training → S2 D training → S1 BERT training).
2. **Evaluate** — synthesizes 3 benchmark prompts via the local GPT-SoVITS API, computes MFCC similarity against reference clips using `librosa`.
3. **Promote** — if the candidate scores higher than the current best, copies weights to `custom_weights/` and backs up the previous set to `backup_prev/`.
4. **Log** — appends results to `history.jsonl` and updates `state.json`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline using 8 verified Great Sage clips (IDs 0008–0161):

| Step | Action |
|---|---|
| 1/5 | Extract phonemes & BERT features (Chinese-RoBERTa + HuBERT) |
| 2/5 | Prepare S2 training data (mel-spectrograms) |
| 3/5 | Train S2 GPT (sequence-to-mel transformer) |
| 4/5 | Train S2 Discriminator (adversarial vocoder refinement) |
| 5/5 | Train S1 BERT (text-to-token predictor) |

Pretrained base weights come from `gsv-v2final-pretrained/` (s2G2333k, s2D2333k, s1bert25hz). Training runs on CUDA device 0 in full precision (`is_half=False`).

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys optimizer, sets sudoers |
| `deploy_tts.yml` | `worker-01` | Writes Piper server.py, restarts service |

The `nightly-tts-train.yml` playbook also grants the `maynard` user passwordless `systemctl` control scoped to TTS services only via `/etc/sudoers.d/raphael-tts-train`.

### Port & Data Flow Map

- **orin-nano:9880** — GPT-SoVITS v2 raw API (synthesis + weight management)
- **orin-nano:8880** — TTS Adapter sidecar (FastAPI, `/v1/audio/speech`)
- **worker-01** — Piper HTTP server (fallback synthesis)

Data flow for a synthesis request:

1. Client → Adapter (port 8880) with text input.
2. Adapter normalizes cadence, syncs weights if changed.
3. Adapter → GPT-SoVITS (port 9880) with reference audio path + parameters.
4. GPT-SoVITS returns WAV bytes → Adapter streams back to client.

### Training Data Flow

1. Source audio lives in `/opt/raphael-tts-dataset/isolated/` (UVR-separated vocal stems from anime episodes).
2. `run_sage_f

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:27 AM EST.*
