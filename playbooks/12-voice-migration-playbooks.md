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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine serves inference on port **9880** via the `gpt-sovits-backend` systemd unit. It uses a two-stage architecture: a SoVITS (S2) model for mel-spectrogram generation and a GPT (S1) model for phoneme-to-token prediction, combined with HuBERT and BERT feature extractors for speaker conditioning.

### Raphael TTS Sidecar (`orin-nano`, port 8880)

A lightweight Piper-based sidecar that provides fast, low-latency speech for short responses. It runs as the `raphael-tts` systemd unit and serves as a fallback or fast-path when the full GPT-SoVITS engine would be overkill.

### Nightly Voice Optimizer (`orin-nano`)

An autonomous retraining script (`autonomous_voice_optimizer.py`) deployed to `/opt/raphael-tts-dataset/train_sage/`. It runs nightly at **03:00 AM** via the `raphael-tts-nightly-train.timer` systemd timer. The script stops inference services, runs fine-tuning on verified voice clips, then restarts services with updated weights. The deprecated `nightly_tts_trainer.py` has been explicitly removed.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer setup |

### `deploy-gpt-sovits.yml` — Engine Installation

1. **System packages:** Installs `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
2. **Repository clone:** Shallow-clones `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`.
3. **Venv + PyTorch:** Creates `/opt/gpt-sovits/venv`, installs JetPack 6 aarch64 PyTorch 2.8.0 and Torchaudio wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release).
4. **Dependency lock:** Strips `torch`/`torchaudio` from the repo's `requirements.txt`, installs remaining deps, then force-reinstalls the JetPack wheels to prevent pip from pulling x86 builds. Also locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12` runtime libs.
5. **Verification:** Runs a Python assertion confirming `torch.cuda.is_available()` and touches `.jp6_cudss0_locked` as an idempotency marker.

### `finetune-gpt-sovits.yml` — Fine-Tuning Pipeline

1. **Stop services:** Halts `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Deploy script:** Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training:** Runs the script with a 1800-second async timeout. The script performs a 5-step pipeline:
   - **[1/5]** Extract phonemes & BERT/HuBERT features from isolated vocal WAVs
   - **[2/5]** Fine-tune SoVITS (S2) model in FP32
   - **[3/5]** Fine-tune GPT (S1) model
   - **[4/5]** Export fine-tuned weights to `/opt/gpt-sovits/custom_weights/`
   - **[5/5]** Validate inference
4. **Restart services:** Restarts both systemd units and waits for port 9880 to open (120s timeout).

### `nightly-tts-train.yml` — Autonomous Retraining

1. **Cleanup:** Removes deprecated `nightly_tts_trainer.py`.
2. **Deploy optimizer:** Copies `autonomous_voice_optimizer.py` to the training directory.
3. **Sudoers rule:** Grants user `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
4. **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `oneshot` unit running as `maynard` with the full CUDA `LD_LIBRARY_PATH`.
5. **Timer:** Enables `raphael-tts-nightly-train.timer` for daily 03:00 AM execution.

### Data Flow & Key Paths

- **Source audio:** Isolated vocal clips in `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET separated WAVs)
- **Training WAVs:** Preprocessed (highpass 80 Hz, 32 kHz mono PCM) in `/opt/raphael-tts-dataset/train_sage/wavs/`
- **Pretrained models:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (gsv-v2final-pretrained checkpoints, chinese-roberta-wwm-ext-large BERT, chinese-hubert-base)
- **Fine-tuned weights output:** `/opt/gpt-sovits/custom_weights/`
- **Experiment logs:** `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`

### Systemd Units on `orin-nano`

- `gpt-sovits-backend` — GPT-SoVITS inference server

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:10 AM EST.*
