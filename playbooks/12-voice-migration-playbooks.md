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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine exposes an HTTP API on port **9880** managed by the `gpt-sovits-backend` systemd unit. It uses fine-tuned weights stored in `/opt/gpt-sovits/custom_weights` to produce a custom "Great Sage" voice persona.

### Raphael TTS Sidecar (`orin-nano`)

A lightweight Piper-based sidecar on port **8880** managed by the `raphael-tts` systemd unit. It provides fast, low-latency speech synthesis as a fallback or for simpler utterances, complementing the heavier GPT-SoVITS engine.

### Nightly Voice Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py` with `autonomous_voice_optimizer.py`. It runs as a oneshot systemd service (`raphael-tts-nightly-train.service`) triggered daily at 03:00 AM by `raphael-tts-nightly-train.timer`. The optimizer autonomously retrains the voice model, stopping inference services to free the Orin Nano's unified memory, running fine-tuning, then restarting services with updated weights.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`).
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Venv + PyTorch:** Creates `/opt/gpt-sovits/venv`, installs JetPack 6 aarch64 PyTorch 2.8.0 and Torchaudio wheels from `nicolofranceschi/jetson-wheels` releases.
4. **Dependency lock:** Installs GPT-SoVITS requirements (excluding torch/torchaudio), then force-reinstalls the JetPack wheels to prevent pip from pulling x86 builds. Also locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification:** Asserts `torch.cuda.is_available()` with the correct `LD_LIBRARY_PATH` and touches a `.jp6_cudss0_locked` sentinel file.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the script with a 1800-second async timeout. The script performs a 5-phase pipeline:
   - **[1/5]** Extract phonemes & BERT features from isolated vocal clips
   - **[2/5]** Fine-tune SoVITS (s2) model
   - **[3/5]** Fine-tune GPT (s1) model
   - **[4/5]** Export fine-tuned weights to `/opt/gpt-sovits/custom_weights`
   - **[5/5]** Validate inference
4. **Restart services:** Brings `gpt-sovits-backend` and `raphael-tts` back online.
5. **Health check:** Waits up to 120s for port 9880 to open.

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd unit:** Installs `raphael-tts-nightly-train.service` as a oneshot unit running as `maynard` with the full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow & Key Paths

- **Source audio:** `/opt/raphael-tts-dataset/isolated/` — UVR-isolated vocal stems (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`)
- **Training wavs:** `/opt/raphael-tts-dataset/train_sage/wavs/` — ffmpeg-processed clips (highpass 80 Hz, 32 kHz mono PCM s16le)
- **Training list:** `train.list` maps wav paths → speaker name → language → transcript text
- **Pretrained models:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` — s2G, s2D, s1bert checkpoints + Chinese RoBERTa & HuBERT
- **Output weights:** `/opt/gpt-sovits/custom_weights/` — consumed by `gpt-sovits

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:31 PM EST.*
