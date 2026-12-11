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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine serves inference on port **9880** via the `gpt-sovits-backend` systemd unit.

### Raphael TTS Sidecar (`orin-nano`)

A fast Piper-based sidecar on port **8880** (`raphael-tts` systemd unit). It provides low-latency fallback speech when the heavier GPT-SoVITS model is busy or during training windows.

### Nightly Voice Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`, this installs `autonomous_voice_optimizer.py` into `/opt/raphael-tts-dataset/train_sage/` and configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered daily at 03:00 AM by `raphael-tts-nightly-train.timer`. The optimizer script has passwordless sudo rights to stop/start/restart both `gpt-sovits-backend` and `raphael-tts` via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages**: installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`).
2. **Clone repo**: shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Python venv**: creates `/opt/gpt-sovits/venv`, installs JetPack 6 aarch64 PyTorch 2.8.0 and Torchaudio 2.8.0 wheels from `nicolofranceschi/jetson-wheels` releases.
4. **Dependency lock**: installs GPT-SoVITS requirements (excluding torch/torchaudio to preserve JetPack wheels), then force-reinstalls the JetPack wheels plus `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` to guarantee CUDA compatibility.
5. **Verification**: runs a Python assertion that `torch.cuda.is_available()` returns `True`, then touches `.jp6_cudss0_locked` as an idempotency marker.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services**: halts `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Deploy script**: copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Run training**: executes the script with a 1800-second async timeout. The script performs a 5-phase pipeline:
   - **[1/5]** Extract phonemes & BERT features from isolated vocal clips (UVR-separated WAVs from `/opt/raphael-tts-dataset/isolated/`), resampled to 32 kHz mono via `ffmpeg` with an 80 Hz highpass filter.
   - **[2/5]** SoVITS S2 fine-tuning (FP32, single GPU).
   - **[3/5]** GPT stage-1 fine-tuning.
   - **[4/5]** Export fine-tuned weights to `/opt/gpt-sovits/custom_weights/`.
   - **[5/5]** Restart inference services.
4. **Restart & verify**: restarts both systemd units, then waits up to 120 seconds for port 9880 to open.

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup**: removes the deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer**: copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule**: grants `maynard` passwordless `systemctl` access scoped to only `gpt-sovits-backend` and `raphael-tts` start/stop/restart.
4. **Systemd unit**: installs `raphael-tts-nightly-train.service` (Type=oneshot, User=maynard) with the full `LD_LIBRARY_PATH` for CUDA 12.6 runtime libs.
5. **Timer**: enables and starts `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow Summary

```
Isolated vocal clips (UVR) → ffmpeg resample → train.list
  → BERT/HuBERT feature extraction → SoVITS S2 training
  → GPT stage-1 training → custom_weights/ export
  → gpt-sovits-backend (port 9880) serves inference
  → raphael-tts sidecar (port 8880) provides fast fallback
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core capability—converts text to spoken audio for Raphael's voice |
| **STT** | Speech-to-Text | Complementary pipeline (faster-whisper) that feeds text into the system

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:28 AM EST.*
