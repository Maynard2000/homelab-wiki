# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved through several iterations, migrating from a simple Piper-based TTS server to a full GPT-SoVITS fine-tuning pipeline with autonomous nightly training. This page documents what is installed, what each component does, and how everything is wired together across multiple nodes.

---

## 1. What Is Installed & Configured

| Component | Node(s) | Purpose |
|-----------|---------|---------|
| **Piper TTS (legacy)** | `pi4-worker-01` | Lightweight ONNX voice synthesis serving the "Amy" voice model |
| **Raphael TTS (Alpine ONNX)** | `pi4-worker-01` (default) | Native Alpine Linux ONNX inference + audio extraction |
| **Raphael Voice (custom ONNX)** | `agx-orin` | Custom-trained `raphael.onnx` model served via systemd on port **8880** |
| **GPT-SoVITS v2 Engine** | `orin-nano` | Full neural TTS engine with fine-tuned weights, inference on port **9880** |
| **Piper Voice Training Pipeline** | `z170n` (GTX 1080 Ti) | GPU-accelerated checkpoint training from HuggingFace base |
| **Autonomous Nightly Optimizer** | `orin-nano` | Scheduled retraining and quality tuning at 03:00 AM daily |

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads an ONNX voice model (`en_US-amy-medium.onnx`) via `onnxruntime` and synthesizes speech from text requests. It uses NumPy for audio buffer manipulation. This is the original lightweight approach—fast, low-resource, but limited in voice quality and expressiveness.

### Raphael TTS Alpine Deployment (`/opt/raphael-tts/`)

Deployed via `deploy_raphael_tts_alpine.yml`, this playbook installs a native Alpine Linux ONNX inference stack on worker nodes. It pulls the `en_US-amy-medium` ONNX model and its JSON config from HuggingFace (URLs base64-encoded to prevent clipboard/terminal path stripping), along with a YouTube audio source for reference extraction. The service runs under user `maynard` in `/opt/raphael-tts/`.

### Raphael Voice on AGX Orin (`agx-orin`)

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`. After copying, it restarts the `raphael-tts` systemd service and then polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) to confirm the service is healthy and serving the correct voice.

### GPT-SoVITS v2 Engine (`orin-nano`)

Deployed via `deploy-gpt-sovits.yml`, this is the heavyweight neural TTS engine. The playbook installs system libraries (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones the GPT-SoVITS repository from GitHub, creates a Python venv, and installs JetPack 6-compatible PyTorch 2.8.0 and Torchaudio wheels for aarch64. It force-locks the CUDA runtime libraries (cuDSS, cuSPARSELt) and verifies GPU availability. The engine serves inference on port **9880** via the `gpt-sovits-backend` systemd service.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`. It stops both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory, then runs a five-stage pipeline: (1) extract phonemes and BERT features from isolated vocal clips, (2) prepare SoVITS training data, (3) fine-tune the SoVITS model in FP32, (4) fine-tune the GPT model, and (5) export final weights. The training uses eight "Great Sage" voice clips—lines like *"Confirmed. Analysis complete. It is a Hippokite herb."*—processed through ffmpeg with highpass filtering at 80 Hz, resampled to 32 kHz mono PCM. After training, both services restart with the new weights and the playbook waits up to 120 seconds for port 9880 to open.

### Autonomous Nightly Optimizer (`orin-nano`)

The `nightly-tts-train.yml` playbook deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and installs a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer runs as user `maynard` with the full CUDA library path configured. A sudoers rule grants passwordless `systemctl` control over only the two TTS services (`gpt-sovits-backend` and `raphael-tts`), allowing the optimizer to stop inference, retrain, and restart services without human intervention. The playbook also removes the deprecated `nightly_tts_trainer.py` script.

### Piper Voice Training Pipeline (`z170n`)

The `deploy_raphael_train_z170n.yml` playbook sets up GPU-accelerated Piper checkpoint training on `z170n` (equipped with a GTX 1080 Ti). It creates a training directory at `/opt/raphael-train/` with its own Python venv and downloads a pre-trained checkpoint from HuggingFace (`epoch=1999-step=164000.ckpt` for the Amy medium model, base64-encoded URL).

---

## 3. How It Is Deployed & Wired Together

### Playbook → Node → Service Mapping

| Playbook | Target Node | Key Actions |
|----------|-------------|-------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py`, sets system clock, restarts service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Installs Alpine ONNX stack, downloads Amy model from HuggingFace |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + JSON, restarts `raphael-tts`, health-checks port 8880 |
| `deploy-gpt-sovits.yml` | `orin-nano` | Full GPT-SoVITS install: CUDA libs, repo clone, venv, JetPack 6 wheels |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs 5-stage fine-tune, restarts on port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, installs systemd timer at 03:00, configures sudoers |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up Piper training venv, downloads checkpoint from HuggingFace |

### Port & Service Topology

| Service | Node | Port | Systemd Unit |
|---------|------|------|--------------|
| Raphael TTS (ONNX) | `agx-orin` | **8880** | `raphael-tts` |
| GPT-SoVITS Backend | `orin-nano` | **9880** | `gpt-sovits-backend` |
| Nightly Trainer | `orin-nano` | — | `raphael-tts-nightly-train.service` (oneshot) |

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal WAVs.
2. **Fine-tuning** processes these through ffmpeg → phoneme extraction → BERT feature encoding → SoVITS + GPT training → weight export to `/opt/gpt-sovits/custom_weights/`.
3. **Inference** loads the exported weights via `gpt-sovits-backend` on port 9880, or the ONNX model via `raphael-tts` on port 8880.
4. **Nightly optimization** runs autonomously at 03:00, stopping inference services, retraining, and restarting—managed entirely through the sudoers-restricted systemctl interface.

### Key Design Decisions

- **Base64-encoded URLs** in Alpine and training playbooks prevent terminal/clipboard path stripping during manual execution.
- **Memory-aware scheduling**: fine-tuning stops both TTS services on the Orin Nano because its unified memory is shared between CPU and GPU.
- **Scoped sudoers**: the nightly optimizer gets passwordless systemctl access to only the two TTS units—no broader privilege escalation.
- **JetPack 6 wheel pinning**: PyTorch and Torchaudio are force-reinstalled after dependency resolution to prevent pip from pulling incompatible x86 or non-JetPack builds.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:10 AM EST.*
