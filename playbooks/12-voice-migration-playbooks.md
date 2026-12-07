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

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`, owned by `maynard`. After copying, it restarts the `raphael-tts` systemd service and then polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) until it returns HTTP 200, confirming the custom voice is loaded and serving.

### GPT-SoVITS v2 Engine (`orin-nano`)

The `deploy-gpt-sovits.yml` playbook performs a full installation on `orin-nano`:

1. **System dependencies** — installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone** — shallow-clones `RVC-Boss/GPT-SoVITS` from GitHub into `/opt/gpt-sovits/repo`.
3. **Python venv** — creates a virtualenv at `/opt/gpt-sovits/venv` and installs JetPack 6-compatible PyTorch 2.8.0 and Torchaudio 2.8.0 wheels (aarch64 builds from `nicolofranceschi/jetson-wheels`).
4. **Dependency lock** — installs GPT-SoVITS requirements while force-locking the JetPack 6 torch/torchaudio versions, plus `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libs. A verification step confirms `torch.cuda.is_available()` before writing a `.jp6_cudss0_locked` sentinel file.

The inference backend runs as the `gpt-sovits-backend` systemd service on port **9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`:

1. **Stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Copies** `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`.
3. **Runs** the script asynchronously (30-minute timeout, 15-second poll).

The script itself executes a five-stage pipeline:

| Stage | What It Does |
|-------|-------------|
| **1/5** | Extracts phonemes and BERT features from isolated vocal clips using GPT-SoVITS's data preparation tools |
| **2/5** | Fine-tunes the SoVITS model (s2G/s2D) from pretrained checkpoints (`gsv-v2final-pretrained`) |
| **3/5** | Fine-tunes the GPT/BERT text-to-phoneme model (s1bert) |
| **4/5** | Exports fine-tuned weights to `/opt/gpt-sovits/custom_weights/` |
| **5/5** | Restarts inference services |

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and convert to PCM S16LE. The training clips are drawn from isolated vocal stems (`raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`) with associated Great Sage dialogue text.

4. **Restarts** `gpt-sovits-backend` and `raphael-tts`, then waits for port 9880 to open (120-second timeout).

### Piper Voice Training on z170n

The `deploy_raphael_train_z170n.yml` playbook sets up GPU-accelerated Piper checkpoint training on `z170n` (equipped with a GTX 1080 Ti). It creates a training directory at `/opt/raphael-train/` with its own virtualenv, pulls a raw dataset zip, and downloads a HuggingFace checkpoint (`en_US-amy-medium`, epoch 1999, step 164000) via a base64-encoded URL.

### Autonomous Nightly Optimizer (`orin-nano`)

The `nightly-tts-train.yml` playbook deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` on `orin-nano`. It also:

- **Removes** the deprecated `nightly_tts_trainer.py`.
- **Grants** `maynard` passwordless sudo for exactly four systemctl operations: start/stop/restart of `gpt-sovits-backend` and `raphael-tts` (via `/etc/sudoers.d/raphael-tts-train`).
- **Installs** a `raphael-tts-nightly-train.service` unit (type `oneshot`, user `maynard`) with the full CUDA `LD_LIBRARY_PATH` set.
- **Enables and starts** the `raphael-tts-nightly-train.timer` to fire daily at **03:00 AM**.

---

## 3. How It Is Deployed & Wired Together

### Port Map

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| `raphael-tts` | **8880** | `agx-orin` | HTTP (health + synthesis) |
| `gpt-sovits-backend` | **9880** | `orin-nano` | HTTP (inference API) |

### Systemd Units

| Unit | Type | Node | Trigger |
|------|------|------|---------|
| `raphael-tts` | service | `agx-orin`, `orin-nano` | Manual / playbook restart |
| `gpt-sovits-backend` | service | `orin-nano` | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | `orin-nano` | Timer at 03:00 AM |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | Daily, enabled |

### Playbook Execution Flow

```
deploy_tts.yml ──────────────► pi4-worker-01  (Piper server.py)
deploy_raphael_tts_alpine.yml ► pi4-worker-01  (Alpine ONNX stack)
migrate-raphael-voice.yml ───► agx-orin        (custom ONNX + health check :8880)
deploy-gpt-sovits.yml ───────► orin-nano       (full engine install)
finetune-gpt-sovits.yml ─────► orin-nano       (stop services → train → restart → wait :9880)
deploy_raphael_train_z170n.yml► z170n          (Piper checkpoint training)
nightly-tts-train.yml ───────► orin-nano       (optimizer script + sudoers + timer)
```

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal stems.
2. **Preprocessing** (`run_sage_finetune.py`) converts stems to 32 kHz mono WAV files in `/opt/raphael-tts-dataset/train_sage/wavs/`, paired with a `train.list` manifest.
3. **Training** produces fine-tuned weights in `/opt/gpt-sovits/custom_weights/`.
4. **Inference** services (`raphael-tts` on `:8880`, `gpt-sovits-backend` on `:9880`) load the latest weights and serve synthesized speech over HTTP.
5. **Nightly optimization** at 03:00 AM re-runs the training loop autonomously, restarting services afterward via the scoped sudoers rule.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:29 PM EST.*
