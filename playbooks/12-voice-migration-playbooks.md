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

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`, owned by `maynard`. It then restarts the `raphael-tts` systemd service and verifies health by polling `http://localhost:8880/health` with up to 5 retries (1-second delay) until a 200 response is received. This is the production voice endpoint on the AGX Orin node.

### GPT-SoVITS v2 Engine (`orin-nano`)

Deployed via `deploy-gpt-sovits.yml`, this is the heavyweight neural TTS engine. The playbook installs system dependencies (CUDA 12.6 libraries, cuDNN 9, ffmpeg, sox, cmake, build-essential), clones the GPT-SoVITS repository from GitHub, creates a Python venv at `/opt/gpt-sovits/venv`, and installs JetPack 6-compatible PyTorch 2.8.0 and Torchaudio wheels for aarch64. It carefully strips `torch`/`torchaudio` from the upstream requirements to avoid overwriting the Jetson-specific builds, then force-locks CUDA runtime libraries (cuDSS, cuSPARSELt) and verifies CUDA availability. The inference backend listens on port **9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The `finetune-gpt-sovits.yml` playbook orchestrates a complete fine-tuning run on `orin-nano`. It first **stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. The `run_sage_finetune.py` script then:

1. **Prepares audio clips** — takes isolated vocal WAVs from `/opt/raphael-tts-dataset/isolated/`, applies an 80 Hz highpass filter via ffmpeg, resamples to 32 kHz mono PCM, and writes them to the training directory.
2. **Builds a training manifest** (`train.list`) mapping each clip to its transcript text (Great Sage dialogue lines).
3. **Runs a 5-stage pipeline**: phoneme/BERT feature extraction → SoVITS model training → GPT model training → weight export → final assembly, using pretrained models (`gsv-v2final-pretrained`, `chinese-roberta-wwm-ext-large`, `chinese-hubert-base`).
4. After training completes, the playbook **restarts** both services and waits for port 9880 to open (120-second timeout).

### Piper Voice Training on z170n

The `deploy_raphael_train_z170n.yml` playbook sets up a GPU training environment on `z170n` (equipped with a GTX 1080 Ti). It creates a venv at `/opt/raphael-train/.venv` and downloads a Piper checkpoint (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL. This pipeline produces the ONNX models that feed into the inference servers above.

### Autonomous Nightly Optimizer (`orin-nano`)

The `nightly-tts-train.yml` playbook deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and configures it as a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The service runs as user `maynard` with the full CUDA `LD_LIBRARY_PATH` set. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless `systemctl start/stop/restart` access to only `gpt-sovits-backend` and `raphael-tts`—nothing else. This allows the optimizer to autonomously stop inference, retrain, and restart services without human intervention.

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
| `raphael-tts` | `agx-orin`, `orin-nano` | service | Manual / playbook restart |
| `gpt-sovits-backend` | `orin-nano` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | Timer at 03:00 AM daily |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Enabled + started by playbook |

### Playbook Execution Flow

```
deploy_raphael_train_z170n.yml  ──►  trains Piper checkpoint on z170n (GTX 1080 Ti)
         │
         ▼
deploy_tts.yml  ──►  pushes server.py to pi4-worker-01, restarts Piper
deploy_raphael_tts_alpine.yml  ──►  installs Alpine ONNX stack on pi4-worker-01
migrate-raphael-voice.yml  ──►  copies raphael.onnx to agx-orin, restarts :8880
         │
         ▼
deploy-gpt-sovits.yml  ──►  installs GPT-SoVITS + JetPack 6 CUDA on orin-nano (:9880)
finetune-gpt-sovits.yml  ──►  stops services → runs run_sage_finetune.py → restarts
nightly-tts-train.yml  ──►  deploys autonomous optimizer + 03:00 AM timer
```

### Data Flow Summary

1. **Training data** originates as isolated vocal WAVs in `/opt/raphael-tts-dataset/isolated/` on `orin-nano`.
2. **Fine-tuning** processes these through ffmpeg preprocessing, then through GPT-SoVITS's 5-stage pipeline, producing custom weights in `/opt/gpt-sovits/custom_weights/`.
3. **Inference** is served by `gpt-sovits-backend` on port 9880 (orin-nano) and `raphael-tts` on port 8880 (agx-orin), both consuming the trained models.
4. **Nightly retraining** runs autonomously at 03:00 AM, stopping inference, retraining with updated quality parameters, and restarting services—all under a scoped sudoers policy.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:50 AM EST.*
