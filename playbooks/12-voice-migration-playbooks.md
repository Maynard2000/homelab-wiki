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

1. **System dependencies**: installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone**: shallow-clones `RVC-Boss/GPT-SoVITS` from GitHub into `/opt/gpt-sovits/repo`.
3. **Python venv**: creates `/opt/gpt-sovits/venv` and installs JetPack 6-compatible PyTorch 2.8.0 and Torchaudio 2.8.0 wheels (aarch64 builds from `nicolofranceschi/jetson-wheels`).
4. **Dependency lock**: installs GPT-SoVITS requirements while force-locking the JetPack 6 torch/torchaudio wheels to prevent pip from pulling incompatible x86 builds. Also installs `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification**: runs a Python assertion that `torch.cuda.is_available()` returns true, then touches a `.jp6_cudss0_locked` sentinel file.

The inference backend runs as `gpt-sovits-backend` on port **9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`. It first **stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. Then it copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/` and executes it asynchronously (30-minute timeout, 15-second poll interval).

The script itself performs a five-stage pipeline:

1. **Audio preparation**: takes isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` (UVR-separated stems), applies an 80 Hz highpass filter via `ffmpeg`, resamples to 32 kHz mono PCM, and writes them into a `train.list` manifest file.
2. **Phoneme & BERT feature extraction**: runs GPT-SoVITS's data preparation step using Chinese RoBERTa and HuBERT pretrained models.
3. **SoVITS (S2) training**: fine-tunes the S2G and S2D models from `gsv-v2final-pretrained` checkpoints.
4. **GPT (S1) training**: fine-tunes the S1 BERT model for text-to-phoneme generation.
5. **Weight export**: copies final weights to `/opt/gpt-sovits/custom_weights/`.

After training completes, the playbook restarts both backend services and waits for port 9880 to open (120-second timeout).

### Piper Training on z170n (`deploy_raphael_train_z170n.yml`)

This playbook deploys a Piper voice training pipeline on `z170n` (equipped with a GTX 1080 Ti). It sets up a virtual environment at `/opt/raphael-train/.venv`, copies a raw dataset zip from `/tmp/raw_dataset.zip`, and downloads a HuggingFace checkpoint (`epoch=1999-step=164000.ckpt` for the Amy medium model) via a base64-encoded URL. Training runs under user `maynard`.

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

This playbook configures fully autonomous nightly retraining on `orin-nano`:

- **Removes** the deprecated `nightly_tts_trainer.py`.
- **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- **Grants** `maynard` passwordless sudo for exactly four systemctl commands: start/stop/restart of `gpt-sovits-backend` and `raphael-tts` (written to `/etc/sudoers.d/raphael-tts-train`).
- **Installs** a `raphael-tts-nightly-train.service` unit (Type=oneshot, runs as `maynard`) that executes the optimizer script with the full CUDA `LD_LIBRARY_PATH`.
- **Enables** `raphael-tts-nightly-train.timer` to fire daily at **03:00 AM**.

---

## 3. How It's Wired Together

### Port Map

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| `raphael-tts` (AGX Orin) | **8880** | `agx-orin` | HTTP (health + synthesis) |
| `gpt-sovits-backend` | **9880** | `orin-nano` | HTTP (inference) |

### Systemd Units

| Unit | Node | Type | Trigger |
|------|------|------|---------|
| `raphael-tts` | `agx-orin` | service | Manual / playbook restart |
| `gpt-sovits-backend` | `orin-nano` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | Timer at 03:00 AM daily |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Enabled & started by playbook |

### Playbook Execution Flow

```
deploy_tts.yml ──────────────► pi4-worker-01  (Piper legacy server)
deploy_raphael_tts_alpine.yml ► pi4-worker-01  (Alpine ONNX stack)
migrate-raphael-voice.yml ───► agx-orin        (custom ONNX voice + health check)
deploy-gpt-sovits.yml ───────► orin-nano       (full GPT-SoVITS install)
finetune-gpt-sovits.yml ─────► orin-nano       (stop services → train → restart)
deploy_raphael_train_z170n.yml► z170n          (Piper checkpoint training)
nightly-tts-train.yml ───────► orin-nano       (autonomous optimizer + timer)
```

### Data Flow for Fine-Tuning

```
Isolated vocal stems (/opt/raphael-tts-dataset/isolated/)
  → ffmpeg highpass + resample → WAV files in train_sage/wavs/
  → train.list manifest (path|experiment|language|text)
  → BERT + HuBERT feature extraction
  → S2 SoVITS fine-tuning (from gsv-v2final-pretrained)
  → S1 GPT fine-tuning
  → custom weights → /opt/gpt-sovits/custom_weights/
  → gpt-sovits-backend restart → port 9880 serves new voice
```

### Key Design Decisions

- **Base64-encoded URLs** in Alpine and z170n playbooks prevent terminal/clipboard mangling of long HuggingFace paths.
- **Service stop before training** on `orin-nano` frees unified memory on the Jetson Orin Nano, which shares RAM between GPU and CPU.
- **Passwordless sudoers** is scoped to exactly four systemctl commands—no blanket sudo access.
- **Async training** with a 30-minute timeout prevents Ansible from hanging indefinitely on long GPU jobs.
- **Sentinel file** (`.jp6_cudss0_locked`) makes the CUDA dependency lock idempotent across repeated playbook runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:25 AM EST.*
