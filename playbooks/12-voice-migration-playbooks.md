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

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`. After copying, it restarts the `raphael-tts` systemd service and then polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) to confirm the service is healthy and serving the correct voice.

### GPT-SoVITS v2 Engine (`orin-nano`)

The `deploy-gpt-sovits.yml` playbook performs a full deployment on `orin-nano`:

1. **System dependencies**: installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone**: pulls `RVC-Boss/GPT-SoVITS` from GitHub into `/opt/gpt-sovits/repo`.
3. **Python venv**: creates `/opt/gpt-sovits/venv` and installs JetPack 6 CUDA 12.6 PyTorch 2.8.0 + Torchaudio wheels (aarch64 builds from `nicolofranceschi/jetson-wheels`).
4. **Dependency lock**: installs GPT-SoVITS requirements while force-locking the JetPack 6 torch/torchaudio versions to prevent pip from pulling incompatible x86 wheels. Also installs `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification**: runs a Python assertion that `torch.cuda.is_available()` returns true, then touches a sentinel file `.jp6_cudss0_locked`.

The inference backend runs as a systemd service (`gpt-sovits-backend`) listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`:

1. **Stops inference services** (`raphael-tts` and `gpt-sovits-backend`) to free the Orin Nano's unified memory for training.
2. **Copies** `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Runs the pipeline** asynchronously (up to 1800 seconds, polling every 15 seconds) with the full CUDA `LD_LIBRARY_PATH` set.
4. **Restarts** both services with the new fine-tuned weights.
5. **Waits** for port 9880 to open (120-second timeout).

The Python script itself executes a 5-step process:
- **Step 1**: Extracts phonemes & BERT features from isolated vocal clips using Chinese RoBERTa and HuBERT pretrained models.
- **Steps 2–5**: Trains the SoVITS model (s2G/s2D) and GPT model using pretrained v2final weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer` checkpoint), producing custom weights in `/opt/gpt-sovits/custom_weights/`.

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and convert to PCM S16LE. The training clips are "Great Sage" voice lines extracted from source material.

### Piper Voice Training Pipeline (`z170n`)

The `deploy_raphael_train_z170n.yml` playbook sets up GPU-accelerated Piper checkpoint training on `z170n` (equipped with a GTX 1080 Ti). It creates a virtual environment at `/opt/raphael-train/.venv` and downloads a specific HuggingFace checkpoint (`epoch=1999-step=164000.ckpt` for `en_US-amy-medium`) via a base64-encoded URL. A raw dataset zip is staged at `/tmp/raw_dataset.zip`.

### Autonomous Nightly Optimizer (`orin-nano`)

The `nightly-tts-train.yml` playbook configures fully autonomous nightly retraining:

1. **Removes** the deprecated `nightly_tts_trainer.py`.
2. **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Grants** `maynard` passwordless `sudo` for only the specific `systemctl start/stop/restart` commands on `gpt-sovits-backend` and `raphael-tts` (via `/etc/sudoers.d/raphael-tts-train`).
4. **Installs** a systemd oneshot service (`raphael-tts-nightly-train.service`) that runs the optimizer script with the full CUDA library path.
5. **Enables** a companion timer (`raphael-tts-nightly-train.timer`) triggered daily at **03:00 AM**.

---

## 3. How It's Wired Together

### Port Map

| Service | Node | Port | Protocol |
|---------|------|------|----------|
| `raphael-tts` | `agx-orin` | 8880 | HTTP (health + synthesis) |
| `gpt-sovits-backend` | `orin-nano` | 9880 | HTTP (inference API) |

### Systemd Units

| Unit | Node | Type | Trigger |
|------|------|------|---------|
| `raphael-tts` | `agx-orin` | service | Manual / playbook restart |
| `gpt-sovits-backend` | `orin-nano` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | Timer at 03:00 AM |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Daily 03:00 AM |

### Playbook Execution Flow

```
deploy_tts.yml ──────────────────► pi4-worker-01 (Piper server.py)
deploy_raphael_tts_alpine.yml ───► pi4-worker-01 (/opt/raphael-tts/)
deploy_raphael_train_z170n.yml ──► z170n (Piper training venv + checkpoint)
deploy-gpt-sovits.yml ───────────► orin-nano (GPT-SoVITS engine + venv)
finetune-gpt-sovits.yml ─────────► orin-nano (stop services → train → restart → wait 9880)
migrate-raphael-voice.yml ───────► agx-orin (copy ONNX → restart → health check 8880)
nightly-tts-train.yml ───────────► orin-nano (deploy optimizer → sudoers → systemd timer)
```

### Data Flow Summary

1. **Training data** (isolated vocal WAVs) lives in `/opt/raphael-tts-dataset/isolated/` on `orin-nano`.
2. **Fine-tuning** preprocesses clips via ffmpeg, extracts BERT/HuBERT features, trains SoVITS + GPT models, and writes custom weights to `/opt/gpt-sovits/custom_weights/`.
3. **Inference** is served by `gpt-sovits-backend` on port 9880, consuming the latest fine-tuned weights.
4. **Nightly optimizer** autonomously stops inference, retrains, restarts services—all without human intervention—leveraging the scoped sudoers rule.
5. **Lightweight nodes** (`pi4-worker-01`, `agx-orin`) serve ONNX models directly with minimal resource overhead, suitable for always-on voice responses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:18 AM EST.*
