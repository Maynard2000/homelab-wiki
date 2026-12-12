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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine listens on port **9880** and serves high-quality speech using fine-tuned weights stored in `/opt/gpt-sovits/custom_weights`.

### Raphael TTS Sidecar (`orin-nano`, port 8880)

A fast Piper-based sidecar that provides low-latency speech synthesis for quick responses, complementing the higher-quality but slower GPT-SoVITS engine.

### Nightly Voice Optimizer (`orin-nano`)

An `autonomous_voice_optimizer.py` script deployed to `/opt/raphael-tts-dataset/train_sage/` that runs nightly at 03:00 AM via the `raphael-tts-nightly-train.timer` systemd unit. It autonomously retrains the GPT-SoVITS model on the "Great Sage" voice clips, stopping inference services during training and restarting them afterward.

---

## 3. How It Is Deployed & Wired Together

### Playbook Pipeline

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`).
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Venv + PyTorch:** Creates a Python 3.10 venv, installs JetPack 6 aarch64 wheels for `torch 2.8.0` and `torchaudio 2.8.0` from the `nicolofranceschi/jetson-wheels` release.
4. **Dependency lock:** Filters out `torch`/`torchaudio` from the repo's `requirements.txt`, installs remaining deps, then force-reinstalls the JetPack wheels to prevent pip from overwriting them with x86 builds.
5. **CUDA validation:** Sets `LD_LIBRARY_PATH` to include cuDSS, cuSPARSELt, and CUDA 12.6 paths, then asserts `torch.cuda.is_available()`.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free Orin Nano's unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the script with a 1800-second async timeout. The script:
   - Preprocesses 8 verified "Great Sage" voice clips from `/opt/raphael-tts-dataset/isolated/` using `ffmpeg` (highpass filter at 80 Hz, resample to 32 kHz mono PCM).
   - Builds a `train.list` file mapping WAV paths to speaker ID and transcript text.
   - Runs a 5-phase pipeline: phoneme/BERT extraction → SoVITS fine-tuning → GPT fine-tuning → weight export to `/opt/gpt-sovits/custom_weights`.
4. **Restart services:** Restarts both systemd units and waits for port 9880 to open (120s timeout).

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes the deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants user `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `oneshot` unit running as `maynard` with the full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow Summary

```
Isolated WAV clips (UVR-stripped vocals)
  → ffmpeg preprocessing (32kHz mono)
    → train.list + phoneme extraction
      → SoVITS v2 fine-tune (FP32)
        → GPT fine-tune
          → custom_weights/ export
            → gpt-sovits-backend reload (port 9880)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core capability—converts text to audible speech for Raphael's voice |
| STT | Speech-to-Text | Complementary pipeline (Whisper) that lets Raphael hear voice input |
| ONNX | Open Neural Network Exchange | Portable model format used by the legacy Piper TTS engine |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform; JetPack 6 ships CUDA 12.6 for Orin Nano |
| venv | Virtual Environment | Isolates Python dependencies so GPT-SoVITS doesn't conflict with system packages |
| UVR | Universal Voice Remover | Tool used to strip vocals from source audio, isol

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:45 AM EST.*
