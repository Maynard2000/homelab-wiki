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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine exposes an HTTP API on port **9880** and uses fine-tuned weights stored in `/opt/gpt-sovits/custom_weights`.

### Raphael TTS Sidecar (`orin-nano`, port 8880)

A lightweight Piper-based sidecar that provides fast, low-latency speech synthesis. It serves as a fallback or quick-response path while the heavier GPT-SoVITS engine handles higher-quality generation.

### Nightly Voice Optimizer (`orin-nano`)

An autonomous retraining script (`autonomous_voice_optimizer.py`) deployed to `/opt/raphael-tts-dataset/train_sage/`. It runs nightly at 03:00 AM via the `raphael-tts-nightly-train.timer` systemd unit. The script stops inference services, runs fine-tuning, then restarts them with updated weights.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Python venv:** Creates `/opt/gpt-sovits/venv` and installs JetPack 6 PyTorch 2.8.0 + Torchaudio aarch64 wheels from `nicolofranceschi/jetson-wheels` releases.
4. **Dependency lock:** Installs GPT-SoVITS requirements (excluding torch/torchaudio), then force-reinstalls the JetPack wheels to prevent pip from pulling incompatible x86 builds. Also locks `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification:** Runs a Python assertion that `torch.cuda.is_available()` returns `True` with the correct `LD_LIBRARY_PATH`.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free Orin Nano's unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the script with a 1800-second async timeout. The script:
   - Preprocesses isolated vocal clips (Great Sage character voice) via `ffmpeg` (highpass filter, 32kHz mono PCM).
   - Builds a `train.list` manifest mapping WAV files to text transcripts.
   - Runs GPT-SoVITS dataset preparation (phoneme extraction, BERT features, HuBERT features).
   - Fine-tunes SoVITS (Stage 2) and GPT (Stage 1) models in FP32.
   - Outputs weights to `/opt/gpt-sovits/custom_weights`.
4. **Restart services:** Brings `gpt-sovits-backend` and `raphael-tts` back up with new weights.
5. **Health check:** Waits up to 120 seconds for port 9880 to open.

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes the deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `oneshot` unit running as `maynard` with the full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow Summary

```
Isolated vocal clips (/opt/raphael-tts-dataset/isolated/)
  → ffmpeg preprocessing → train_sage/wavs/
  → GPT-SoVITS dataset prep (BERT, HuBERT, phonemes)
  → FP32 fine-tuning (SoVITS S2 + GPT S1)
  → custom_weights/
  → gpt-sovits-backend (port 9880) serves inference
  → raphael-tts sidecar (port 8880) for fast fallback
```

### Key Ports & Services

- **9880** — GPT-SoVITS v2 inference API (neural, high-quality)
- **8880** — Raphael TTS sidecar (Piper, low-latency)
- **Systemd units:** `gpt-sovits-backend`, `raphael-tts`, `raphael-tts-nightly-train.service`, `raphael-tts-nightly-train.timer`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core capability—converts text to audible speech for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:21 PM EST.*
