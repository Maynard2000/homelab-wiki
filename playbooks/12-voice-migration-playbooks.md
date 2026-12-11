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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine serves inference on port **9880** via the `gpt-sovits-backend` systemd unit. It uses fine-tuned weights stored in `/opt/gpt-sovits/custom_weights` to produce a voice modelled after the "Great Sage" character from *Tensei Shitara Slime Datta Ken*.

### Raphael TTS Sidecar (`orin-nano`, port 8880)

A fast Piper-based sidecar managed by the `raphael-tts` systemd unit. It provides low-latency speech for quick responses while the heavier GPT-SoVITS engine handles premium voice output.

### Nightly Voice Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`, this installs `autonomous_voice_optimizer.py` into `/opt/raphael-tts-dataset/train_sage/`. A systemd oneshot service (`raphael-tts-nightly-train.service`) runs it daily at 03:00 AM via `raphael-tts-nightly-train.timer`. The optimizer can autonomously stop/restart the TTS services (granted via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`) to free unified memory for training, then restart them with updated weights.

> **Deprecated:** The old `nightly_tts_trainer.py` is explicitly removed by the playbook.

---

## 3. How It Is Deployed & Wired Together

### Playbook Pipeline

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Clone repo:** shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Venv + PyTorch:** creates `/opt/gpt-sovits/venv`, installs JetPack 6 aarch64 wheels for PyTorch 2.8.0 and Torchaudio 2.8.0 from `nicolofranceschi/jetson-wheels` releases.
4. **Dependency lock:** strips `torch`/`torchaudio` from `requirements.txt`, installs remaining deps, then force-reinstalls the JetPack wheels to prevent pip from pulling x86 builds. Also locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12`.
5. **Verification:** imports `torch`, `torchaudio`, `transformers` and asserts `torch.cuda.is_available()`.

### `finetune-gpt-sovits.yml` — Fine-Tuning Run

1. **Stop services:** halts `raphael-tts` and `gpt-sovits-backend` to free Orin Nano's unified memory.
2. **Deploy script:** copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute pipeline:** runs the script with a 1800-second async timeout. The script:
   - Preprocesses 8 isolated vocal clips (UVR-MDX-NET separated) via `ffmpeg` (highpass 80 Hz, 32 kHz mono PCM).
   - Builds a `train.list` manifest.
   - Runs GPT-SoVITS v2 dataset preparation (phoneme extraction, BERT features, HuBERT features).
   - Fine-tunes SoVITS (s2) and GPT (s1) stages in FP32.
   - Exports final weights to `/opt/gpt-sovits/custom_weights`.
4. **Restart services:** brings `gpt-sovits-backend` and `raphael-tts` back up.
5. **Health check:** waits for port **9880** on `127.0.0.1` (120-second timeout).

### `nightly-tts-train.yml` — Autonomous Retraining

1. Removes deprecated `nightly_tts_trainer.py`.
2. Deploys `autonomous_voice_optimizer.py` (mode 0755, owned by `maynard`).
3. Writes scoped sudoers rule allowing `maynard` to start/stop/restart only `gpt-sovits-backend` and `raphael-tts`.
4. Installs `raphael-tts-nightly-train.service` (Type=oneshot, User=maynard) with full `LD_LIBRARY_PATH` for CUDA 12.6 runtime libs.
5. Enables and starts `raphael-tts-nightly-train.timer` (daily at 03:00).

### Key Paths & Ports

- **`/opt/gpt-sovits/repo`** — GPT-SoVITS source code
- **`/opt/gpt-sovits/venv`** — Python 3.10 virtualenv with JetPack 6 PyTorch
- **`/opt/gpt-sovits/custom_weights`** — Fine-tuned model weights
- **`/opt/raphael-tts-dataset/isolated`** — Source vocal clips (UVR-separated)
- **`/opt/raphael-tts-dataset/train_sage`** — Training scripts and manifests
- **Port 9880** — GPT-SoVITS inference API
- **Port 8880

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:13 AM EST.*
