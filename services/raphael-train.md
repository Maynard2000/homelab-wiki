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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `ansible.builtin.debug`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System dependencies** — installs audio codecs, build tools, and Python headers via `apt`.
2. **Directory scaffolding** — creates `/opt/raphael-train/`, `work/`, and `base_ckpt/` owned by the training user (default: `maynard`).
3. **Dataset transfer** — copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** — fetches `https://github.com/rhasspy/piper.git` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + ML stack** — creates `.venv` and installs all dependencies via `pip`.
6. **Editable install + Cython build** — installs `piper-train` with `--no-deps` and compiles the `monotonic_align` C extension (guarded by a `creates:` check so it only runs once).
7. **Base checkpoint download** — retrieves `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL, stored in `base_ckpt/`.
8. **Training wrapper** — deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook:

1. **Stops inference services** — halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory.
2. **Copies the training script** — places `run_sage_finetune.py` into the training directory.
3. **Executes fine-tuning** — runs the script asynchronously (up to 1800 s, polling every 15 s) with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries.
4. **Restarts services** — brings `gpt-sovits-backend` and `raphael-tts` back up with the new weights.
5. **Health check** — waits for port `9880` on `127.0.0.1` (up to 120 s) to confirm the backend is serving.

The Python script (`run_sage_finetune.py`) executes a five-stage pipeline:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data-prep with `chinese-roberta-wwm-ext-large` BERT and `chinese-hubert-base` HuBERT |
| 2/5 | (Intermediate prep) | Continues dataset preparation |
| 3/5 | (Intermediate prep) | Continues dataset preparation |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32 precision; skips if `raphael_sage_e8*.pth` already exists |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch size 2, saves every 5 epochs; uses `gloo` process-group backend |

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and encode as PCM S16LE. Eight specific clips (IDs `0008`–`0161`) are selected from the isolated vocal stems and written into `train.list` with speaker tag `raphael_sage` and language `en`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper)
├── mine-sage-dataset.yml            → orin-nano (mining)
├── finetune-gpt-sovits.yml          → orin-nano (fine-tuning)
└── files/
    └── run_sage_finetune.py         → copied to orin-nano
```

### GPU Memory Coordination

Both nodes run inference services that compete with training for GPU memory:

- **z170n**: `run_training.sh` detects whether `llama-server` is active, pauses it during training, and resumes it afterward.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` via `systemctl` before training and restarts them after, then waits for port 9880 to confirm readiness.

### Data Flow

```
Source audio → mine_and_align_sage.py (orin-nano)
    → /opt/raphael-tts-dataset/isolated/ (UVR vocal stems)
    → run_sage_finetune.py (ffmpeg preprocessing → train.list)
    → GPT-SoVITS stage 1 (GPT semantic) + stage 2 (SoVITS vocoder)
    → /opt/gpt-sovits/custom_weights/ (raphael_sage_e*.ckpt, raphael_sage_e*.pth)
    → gpt-sovits-backend restarts, loads new weights, serves on :9880
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference serving fine-tuned weights |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- The Cython build step uses `creates:` to skip if `core.so` already exists.
- The checkpoint download uses `creates:` to skip if `amy_medium.ckpt` is present.
- SoVITS stage-4 training skips if `raphael_sage_e8*.pth` weights already exist in `custom_weights/`.

This ensures repeated playbook runs are safe and only perform work that is actually needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:30 UTC.*
