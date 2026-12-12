# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved from a lightweight Piper-based TTS server on `worker-01` to a full GPT-SoVITS v2 fine-tuning pipeline with autonomous nightly retraining on the Orin Nano. This page documents what is installed, what each component does, and how everything is wired together.

---

## 1. What Is Installed & Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper TTS (legacy) | `worker-01` | Lightweight ONNX "Amy" voice server |
| GPT-SoVITS v2 Engine | `orin-nano` | Neural TTS with fine-tuned weights, port **9880** |
| Raphael TTS Sidecar | `orin-nano` | Fast Piper-based sidecar, port **8880** |
| Nightly Voice Optimizer | `orin-nano` | Retraining at 03:00 AM via systemd timer |

> **Note:** The `z170n` (GTX 1080 Ti) node referenced in earlier revisions has been removed from the TTS pipeline. All GPU training now runs on `orin-nano`. The former `pi4-worker-01` hostname has been renamed to `worker-01` across inventory, telemetry, and playbooks.

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py` on `worker-01`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads the `en_US-amy-medium.onnx` voice model via `onnxruntime` and synthesizes speech from text requests. NumPy handles audio buffer manipulation. This is the original lightweight approach—fast and low-resource, but limited in voice quality. Deployed by `deploy_tts.yml`.

### GPT-SoVITS v2 Engine (`orin-nano`)

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine listens on port **9880** and serves high-quality speech using fine-tuned weights stored in `/opt/gpt-sovits/custom_weights`.

### Raphael TTS Sidecar (`orin-nano`)

A fast Piper-based sidecar on port **8880** that provides low-latency speech synthesis for time-sensitive responses. It acts as a fallback when the heavier GPT-SoVITS engine is busy or during training windows.

### Nightly Voice Optimizer (`orin-nano`)

An autonomous retraining script (`autonomous_voice_optimizer.py`) deployed to `/opt/raphael-tts-dataset/train_sage/`. It runs nightly at 03:00 AM via the `raphael-tts-nightly-train.timer` systemd unit. The script stops inference services, runs fine-tuning, then restarts them with updated weights.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Python venv:** Creates `/opt/gpt-sovits/venv` and installs JetPack 6 PyTorch 2.8.0 + Torchaudio aarch64 wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release).
4. **Dependency lock:** Strips `torch`/`torchaudio` from upstream `requirements.txt`, installs remaining deps, then force-reinstalls the JetPack wheels to prevent version drift. Also locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification:** Imports `torch`, `torchaudio`, and `transformers` with explicit `LD_LIBRARY_PATH` to confirm CUDA availability, then touches `.jp6_cudss0_locked` as an idempotency marker.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free Orin Nano unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the script with a 1800-second async timeout. The script performs a 5-phase pipeline:
   - **[1/5]** Extract phonemes & BERT features from isolated vocal WAVs (highpass-filtered, resampled to 32 kHz mono PCM).
   - **[2/5]** Fine-tune SoVITS (singer/voice encoder) using pretrained `s2G2333k.pth`.
   - **[3/5]** Fine-tune GPT (text-to-semantic-token model) using `s1bert25hz` checkpoint.
   - **[4/5]** Export fine-tuned weights to `/opt/gpt-sovits/custom_weights`.
   - **[5/5]** Validate inference with exported weights.
4. **Restart services:** Brings `gpt-sovits-backend` and `raphael-tts` back online.
5. **Health check:** Waits up to 120 seconds for port 9880 to open.

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `oneshot` unit running as `maynard` with full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow Summary

```
Isolated vocal clips (/opt/raphael-tts-dataset/isolated/)
  → ffmpeg highpass + resample → train_sage/wavs/
  → BERT/HuBERT feature extraction
  → SoVITS fine-tune → GPT fine-tune
  → custom_weights/ → gpt-sovits-backend (port 9880)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core capability—converts text to audible speech for Raphael's voice |
| ONNX | Open Neural Network Exchange | Portable model format used by Piper for lightweight inference |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform; JetPack 6 ships CUDA 12.6 |
| cuDNN | CUDA Deep Neural Network library | Accelerates neural network primitives on GPU |
| BERT |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:00 AM EST.*
