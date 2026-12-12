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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine listens on port **9880** and is managed by the `gpt-sovits-backend` systemd unit.

### Raphael TTS Sidecar (`orin-nano`)

A lightweight Piper-based sidecar on port **8880**, managed by the `raphael-tts` systemd unit. It provides fast, low-latency speech for simple responses while the heavier GPT-SoVITS engine handles expressive, fine-tuned voice output.

### Nightly Voice Optimizer (`orin-nano`)

An `autonomous_voice_optimizer.py` script deployed to `/opt/raphael-tts-dataset/train_sage/` that runs nightly at 03:00 AM via the `raphael-tts-nightly-train.timer` systemd timer. It autonomously retrains the GPT-SoVITS model on curated voice clips, stopping inference services to free the Orin Nano's unified memory, running fine-tuning, then restarting services with updated weights.

---

## 3. How It Is Deployed & Wired Together

### Playbook Pipeline

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Venv + PyTorch:** Creates `/opt/gpt-sovits/venv`, installs JetPack 6 aarch64 PyTorch 2.8.0 and Torchaudio 2.8.0 wheels from `nicolofranceschi/jetson-wheels` releases.
4. **Dependency lock:** Filters out `torch`/`torchaudio` from the repo's `requirements.txt`, installs remaining deps, then force-reinstalls the JetPack wheels to prevent pip from overwriting them with x86 builds.
5. **CUDA validation:** Sets `LD_LIBRARY_PATH` to include cuDSS, cuSPARSELt, and CUDA 12.6 paths, then asserts `torch.cuda.is_available()`.

### `finetune-gpt-sovits.yml` — Fine-Tuning Run

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the 5-phase pipeline (phoneme extraction → BERT features → SoVITS training → GPT training → weight export) with a 1800-second async timeout.
4. **Restart services:** Brings both TTS units back online with new weights.
5. **Health check:** Waits up to 120 seconds for port 9880 to open.

### `run_sage_finetune.py` — Training Script Details

- **Source audio:** Isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` (Great Sage character voice lines).
- **Preprocessing:** Uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono PCM S16LE.
- **Pretrained models:** Loads `s2G2333k.pth`, `s2D2333k.pth`, and `s1bert25hz` checkpoints from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.
- **Output weights:** Exported to `/opt/gpt-sovits/custom_weights/`.

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `oneshot` unit running as `maynard` with full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow Summary

```
Isolated WAV clips → ffmpeg preprocess → train.list
    → GPT-SoVITS dataset prep (phonemes + BERT)
    → SoVITS v2 fine-tune (FP32)
    → GPT fine-tune
    → Export weights to /opt/gpt-sovits/custom_weights/
    → Restart gpt-sovits-backend (port 9880)
    → Restart raphael-tts sidecar (port 8880)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core capability—converts text to spoken audio for voice responses |
| **STT** | Speech-to-Text | Complementary pipeline (faster-whisper) that feeds text into the LLM |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:30 AM EST.*
