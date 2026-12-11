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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine exposes an HTTP API on port **9880** and uses fine-tuned weights stored in `/opt/gpt-sovits/custom_weights`. The deployment playbook (`deploy-gpt-sovits.yml`) installs system audio libraries (ffmpeg, sox, libsox), CUDA 12.6 runtime libraries, cuDNN 9, and locks the torch/torchaudio versions to prevent pip from pulling incompatible x86 wheels.

### Raphael TTS Sidecar (`orin-nano`, port 8880)

A fast Piper-based sidecar service managed by the `raphael-tts` systemd unit. It provides low-latency speech synthesis for short responses while the heavier GPT-SoVITS engine handles longer, higher-quality output. Both services are restarted together after fine-tuning completes.

### Nightly Voice Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py` with `autonomous_voice_optimizer.py`. It runs as a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered daily at 03:00 AM by `raphael-tts-nightly-train.timer`. The optimizer autonomously stops inference services, retrains on fresh data, and restarts services—all without human intervention. A scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only the two TTS services.

---

## 3. How It Is Deployed & Wired Together

### Playbook Pipeline

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Clone repo, build venv, install CUDA wheels |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services, run fine-tune, restart |
| `nightly-tts-train.yml` | `orin-nano` | Deploy optimizer + systemd timer |

### Fine-Tuning Data Flow (`run_sage_finetune.py`)

1. **Source clips** live in `/opt/raphael-tts-dataset/isolated/` as UVR-isolated vocal WAVs (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).
2. **Preprocessing** — ffmpeg applies a highpass filter at 80 Hz, resamples to 32 kHz mono PCM S16LE, and writes to `/opt/raphael-tts-dataset/train_sage/wavs/`.
3. **Training list** — a pipe-delimited `train.list` maps each WAV to the experiment name `raphael_sage`, language `en`, and the reference transcript text.
4. **5-phase training** — the script orchestrates: phoneme/BERT extraction → SoVITS (s2) fine-tuning → GPT (s1) fine-tuning → weight export to `/opt/gpt-sovits/custom_weights`.
5. **Pretrained bases** — uses `gsv-v2final-pretrained` checkpoints (s2G2333k, s2D2333k, s1bert25hz), Chinese RoBERTa BERT, and HuBERT feature extractors.

### Systemd Units & Ports

- **`gpt-sovits-backend`** — serves the GPT-SoVITS inference API on `127.0.0.1:9880`.
- **`raphael-tts`** — serves the Piper sidecar on port `8880`.
- **`raphael-tts-nightly-train.service`** — oneshot unit, runs `autonomous_voice_optimizer.py` under user `maynard` with full CUDA `LD_LIBRARY_PATH`.
- **`raphael-tts-nightly-train.timer`** — activates daily at 03:00 AM.

### Memory Management

The `finetune-gpt-sovits.yml` playbook explicitly **stops** both `raphael-tts` and `gpt-sovits-backend` before training to free the Orin Nano's unified memory pool, then restarts them after fine-tuning completes and waits up to 120 seconds for port 9880 to become available.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core capability—converts text to spoken audio for voice responses |
| **STT** | Speech-to-Text | Complementary pipeline (faster-whisper) that feeds text into the system |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for lightweight inference |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU parallel computing platform; JetPack 6 ships CUDA 12.6 |
| **cuDNN** | CUDA Deep Neural Network library | Accelerates neural network primitives on GPU |
| **UVR** | Universal Voice Remover | Tool that isolates vocals from music/mixed audio for clean training data |
| **BERT** | Bidirectional Encoder Representations from Transformers | Extracts phoneme/linguistic features for GPT-SoVITS conditioning |
| **HuBERT** | Hidden-Unit BERT | Self-supervised speech representation model used as audio feature extractor |
| **PCM** | Pulse Code Modulation | Raw digital audio format (S16LE = 16-bit little-endian) |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire TTS stack reproducible and version-controlled |
| **Venv** | Virtual Environment | Isolated Python environment preventing dependency

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:45 PM EST.*
