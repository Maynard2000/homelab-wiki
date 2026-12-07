# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved through several iterations, migrating from a simple Piper-based TTS server to a full GPT-SoVITS fine-tuning pipeline with autonomous nightly training. This page documents what is installed, what each component does, and how everything is wired together across multiple nodes.

---

## 1. What Is Installed & Configured

| Component | Node(s) | Purpose |
|-----------|---------|---------|
| **Piper TTS (legacy)** | `pi4-worker-01` | Lightweight ONNX voice synthesis serving the "Amy" voice model via `/opt/piper/server.py` |
| **Raphael TTS (Alpine ONNX)** | `pi4-worker-01` (default) | Native Alpine Linux ONNX inference + audio extraction deployed to `/opt/raphael-tts/` |
| **Raphael Voice (custom ONNX)** | `agx-orin` | Custom-trained `raphael.onnx` model served via `raphael-tts` systemd service on port **8880** |
| **GPT-SoVITS v2 Engine** | `orin-nano` | Full neural TTS engine with fine-tuned weights, inference backend on port **9880** |
| **Piper Voice Training Pipeline** | `z170n` (GTX 1080 Ti) | GPU-accelerated checkpoint training from HuggingFace base model |
| **Autonomous Nightly Optimizer** | `orin-nano` | Scheduled retraining and quality tuning at 03:00 AM daily via systemd timer |

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads an ONNX voice model (`en_US-amy-medium.onnx`) via `onnxruntime` and synthesizes speech from text requests. It uses NumPy for audio buffer manipulation. This is the original lightweight approach—fast, low-resource, but limited in voice quality and expressiveness. The `deploy_tts.yml` playbook pushes this server script directly onto `pi4-worker-01` and restarts the service.

### Raphael TTS Alpine Deployment (`/opt/raphael-tts/`)

Deployed via `deploy_raphael_tts_alpine.yml`, this playbook installs a native Alpine Linux ONNX inference stack on worker nodes. It pulls the `en_US-amy-medium` ONNX model and its JSON config from HuggingFace (URLs are base64-encoded to prevent clipboard/terminal path stripping), along with a YouTube audio source for reference extraction. The service runs under user `maynard` in `/opt/raphael-tts/`.

### Raphael Voice on AGX Orin (`agx-orin`)

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`, owned by `maynard` with mode `0644`. After copying, it restarts the `raphael-tts` systemd service and then polls `http://localhost:8880/health` up to 5 times (1-second delay) until it returns HTTP 200, confirming the new voice is loaded and serving.

### GPT-SoVITS v2 Engine (`orin-nano`)

The `deploy-gpt-sovits.yml` playbook performs a full installation on `orin-nano`:

1. **System dependencies** — installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone** — shallow-clones `RVC-Boss/GPT-SoVITS` from GitHub into `/opt/gpt-sovits/repo`.
3. **Python venv** — creates `/opt/gpt-sovits/venv` and installs JetPack 6-compatible PyTorch 2.8.0 and Torchaudio 2.8.0 wheels (aarch64 builds from `nicolofranceschi/jetson-wheels`).
4. **Dependency lock** — strips `torch`/`torchaudio`/`torchvision` from the repo's `requirements.txt`, installs everything else, then force-reinstalls the JetPack wheels to prevent pip from overwriting them with x86 builds. Also installs `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification** — runs a Python one-liner asserting `torch.cuda.is_available()` and prints version strings, then touches a `.jp6_cudss0_locked` sentinel file.

The inference backend listens on port **9880** as a systemd service named `gpt-sovits-backend`.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`:

1. **Stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Copies** `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`.
3. **Runs** the script asynchronously (up to 1800 seconds, polling every 15 seconds) with the full CUDA `LD_LIBRARY_PATH` set.

The script itself executes a 5-step pipeline:

| Step | Action |
|------|--------|
| 1/5 | Extract phonemes & BERT features from isolated vocal WAVs using GPT-SoVITS's data preparation tools |
| 2/5 | Fine-tune the SoVITS model (s2G2333k pretrained weights) |
| 3/5 | Fine-tune the GPT/BERT model (s1bert25hz pretrained checkpoint) |
| 4/5 | Copy resulting weights to `/opt/gpt-sovits/custom_weights/` |
| 5/5 | (Final validation) |

Training data comes from 8 isolated vocal clips (`raphael_0008` through `raphael_0161`) processed through `ffmpeg` with an 80 Hz highpass filter, resampled to 32 kHz mono PCM. Each clip is paired with its transcript text in a `train.list` file.

4. **Restarts** both services and waits for port 9880 to open (120-second timeout).

### Piper Voice Training on z170n

The `deploy_raphael_train_z170n.yml` playbook sets up GPU-accelerated Piper checkpoint training on `z170n` (equipped with a GTX 1080 Ti). It creates a training directory at `/opt/raphael-train` with its own venv, and downloads a HuggingFace checkpoint (`epoch=1999-step=164000.ckpt` for the Amy medium model) via a base64-encoded URL. A raw dataset zip is expected at `/tmp/raw_dataset.zip`.

### Autonomous Nightly Optimizer (`orin-nano`)

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimization system:

1. **Removes** the deprecated `nightly_tts_trainer.py`.
2. **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Configures sudoers** — grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart), written to `/etc/sudoers.d/raphael-tts-train` with mode `0440` and validated via `visudo`.
4. **Installs** a systemd oneshot service `raphael-tts-nightly-train.service` running as `maynard` with the full CUDA library path.
5. **Enables** a companion timer (`raphael-tts-nightly-train.timer`) that triggers at **03:00 AM daily**.

---

## 3. How It All Wires Together

### Port Map

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| `raphael-tts` | 8880 | `agx-orin` | HTTP (health + synthesis) |
| `gpt-sovits-backend` | 9880 | `orin-nano` | HTTP (inference) |

### Systemd Units

| Unit | Type | Node | Trigger |
|------|------|------|---------|
| `raphael-tts` | service | `agx-orin`, `orin-nano` | Manual / playbook restart |
| `gpt-sovits-backend` | service | `orin-nano` | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | `orin-nano` | Timer at 03:00 AM |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | Daily schedule |

### Playbook Flow Summary

```
deploy_tts.yml              → pi4-worker-01   (legacy Piper server)
deploy_raphael_tts_alpine.yml → pi4-worker-01 (Alpine ONNX stack)
migrate-raphael-voice.yml   → agx-orin        (custom ONNX voice + health check)
deploy-gpt-sovits.yml       → orin-nano       (full GPT-SoVITS install)
finetune-gpt-sovits.yml     → orin-nano       (fine-tune on Sage clips)
deploy_raphael_train_z170n.yml → z170n        (Piper checkpoint training)
nightly-tts-train.yml       → orin-nano       (autonomous 03:00 optimizer)
```

### Data Flow

Audio source material (YouTube reference clips) is isolated into vocal stems in `/opt/raphael-tts-dataset/isolated/`. The fine-tuning script processes these into 32 kHz mono WAVs in `/opt/raphael-tts-dataset/train_sage/wavs/`, pairs them with transcripts, and runs GPT-SoVITS's data preparation and training stages. Resulting weights land in `/opt/gpt-sovits/custom_weights/` and are picked up by the `gpt-sovits-backend` service on restart. The nightly optimizer repeats this cycle autonomously, using the sudoers grant to stop inference services, retrain, and restart them—all without human intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:43 AM EST.*
