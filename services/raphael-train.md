# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node | GPU | Role |
|------|-----|------|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training (transfer learning from `en_US-amy-medium`) |
| `orin-nano` | Jetson Orin Nano (unified memory) | GPT-SoVITS v2 fine-tuning + dataset mining |

### Directory Layout

| Path | Node | Purpose |
|------|------|---------|
| `/opt/raphael-train/` | z170n | Root of the Piper training pipeline |
| `/opt/raphael-train/.venv/` | z170n | Python virtualenv with ML/audio stack |
| `/opt/raphael-train/piper/` | z170n | Cloned Piper repo (`master` branch) |
| `/opt/raphael-train/base_ckpt/` | z170n | Downloaded base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | z170n | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | orin-nano | Shared dataset root (isolated vocals, training lists) |
| `/opt/raphael-tts-dataset/isolated/` | orin-nano | UVR-isolated vocal stems (source audio) |
| `/opt/raphael-tts-dataset/train_sage/` | orin-nano | Prepared training clips, logs, and lists |
| `/opt/gpt-sovits/repo/` | orin-nano | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | orin-nano | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | orin-nano | Output directory for fine-tuned `.pth` and `.ckpt` weights |

### System Packages (z170n)

Installed via `apt`: `ffmpeg`, `espeak-ng`, `libsndfile1`, `libsndfile1-dev`, `python3-venv`, `python3-dev`, `build-essential`, `git`, `curl`, `zip`, `unzip`.

### Python Dependencies (z170n venv)

`numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`, plus `piper-train` installed in editable mode with its `monotonic_align` Cython extension compiled via `build_monotonic_align.sh`.

---

## 2. What Each Component Does

### Dataset Mining (`mine-sage-dataset.yml`)

Runs on `orin-nano`. Deploys and executes `mine_and_align_sage.py`, which autonomously extracts and aligns transcript-verified audio clips from source material. The script uses the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python` and outputs aligned clips to the dataset root.

### GPT-SoVITS Fine-Tuning (`run_sage_finetune.py`)

A five-stage pipeline executed on `orin-nano`:

| Stage | Description |
|-------|-------------|
| **1/5** | Extract phonemes and BERT features from prepared WAV clips using pretrained `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` models |
| **2/5** | (Data preparation continuation) |
| **3/5** | (Configuration and validation) |
| **4/5** | Fine-tune the **SoVITS vocoder** for 8 epochs in FP32 precision using `s2_train.py` with pretrained `s2G2333k.pth` |
| **5/5** | Fine-tune the **GPT semantic model** for 10 epochs, batch size 2, FP32 precision using `s1_train.py` with pretrained `s1bert25hz-5kh-longer` checkpoint |

Audio preprocessing applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and encodes as PCM S16LE via `ffmpeg`. Eight specific dialogue clips from the "Great Sage" character are used, identified by clip IDs (0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161).

The script patches the process group backend from `nccl` to `gloo` for compatibility with the Orin Nano's architecture. After training, it locates the latest SoVITS (`.pth`) and GPT (`.ckpt`) weights and writes an inference configuration referencing the BERT and HuBERT base paths.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. Installs system and Python dependencies
2. Copies `raw_dataset.zip` from `ai-master` to the target node
3. Clones the Piper repository from GitHub
4. Creates the virtualenv and installs the ML stack
5. Builds the `monotonic_align` Cython extension (idempotent via `creates` guard)
6. Downloads the base `en_US-amy-medium` checkpoint from Hugging Face (URL stored base64-encoded)
7. Deploys `run_training.sh` — a wrapper script that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward

### Service Coordination (`finetune-gpt-sovits.yml`)

Before training on `orin-nano`, the playbook stops two systemd services to reclaim unified memory:

- `raphael-tts` — the TTS inference service
- `gpt-sovits-backend` — the GPT-SoVITS inference backend (listens on port **9880**)

After training completes, both services are restarted with the new fine-tuned weights. The playbook then waits up to 120 seconds for port 9880 to become available, confirming the backend is healthy.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
homelab-iac (control node)
  │
  ├── mine-sage-dataset.yml ──► orin-nano (dataset mining)
  │
  ├── finetune-gpt-sovits.yml ──► orin-nano (GPT-SoVITS training)
  │       copies run_sage_finetune.py → /opt/raphael-tts-dataset/train_sage/
  │       runs async (1800s timeout, 15s poll)
  │
  └── deploy_raphael_train_z170n.yml ──► z170n (Piper training)
          targets {{ target_worker | default('z170n') }}
          runs as user {{ ansible_user | default('maynard') }}
```

### Data Flow

1. **Source audio** is isolated (UVR-MDX-NET-Inst_HQ_3 vocal separation) and stored in `/opt/raphael-tts-dataset/isolated/` on `orin-nano`.
2. **Mining** (`mine_and_align_sage.py`) produces transcript-aligned clips.
3. **Preprocessing** (`run_sage_finetune.py`) converts isolated WAVs to 32 kHz mono PCM, writes a `train.list` file with pipe-delimited entries (`path|speaker|language|text`).
4. **Training** produces weights in `/opt/gpt-sovits/custom_weights/` named `raphael_sage_e*.pth` (SoVITS) and `raphael_sage-e*.ckpt` (GPT).
5. **Inference restart** loads the new weights into `gpt-sovits-backend` on port 9880.

### Key Ports and Services

| Service | Port | Node | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | 9880 | orin-nano | TTS inference API |
| `raphael-tts` | — | orin-nano | TTS orchestration |
| `llama-server` | — | z170n | LLM inference (paused during Piper training) |

### Idempotency and Safety

- The Piper checkpoint download uses a `creates` guard to skip if already present.
- The Cython build uses a `creates` guard on `core.so`.
- The SoVITS fine-tuning step checks for existing `raphael_sage_e8*.pth` weights before re-running.
- GPU memory contention is handled by stopping inference services before training and restarting them after, with a port-health check to confirm recovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:04 UTC.*
