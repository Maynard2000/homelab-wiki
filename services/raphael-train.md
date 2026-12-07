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

Runs on `orin-nano`. Copies a script called `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `ansible.builtin.debug`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System dependencies** are installed via `apt`.
2. **Directory structure** is created under `/opt/raphael-train/` (owned by the `maynard` user).
3. **Raw dataset** is copied from the control node (`/tmp/raw_dataset.zip` → `/opt/raphael-train/raw_dataset.zip`).
4. **Piper repo** is cloned from `https://github.com/rhasspy/piper.git` (master branch).
5. **Virtualenv** is created and populated with the ML/audio stack.
6. **`piper-train`** is installed in editable mode (`--no-deps`) and the `monotonic_align` Cython extension is compiled (idempotent via `creates:` guard).
7. **Base checkpoint** (`amy_medium.ckpt`, epoch 1999 / step 164000) is downloaded from Hugging Face via a base64-encoded URL.
8. **Background runner** (`run_training.sh`) is deployed — a wrapper script that pauses `llama-server` during training to free GPU memory, then restores it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** — `raphael-tts` and `gpt-sovits-backend` systemd units are stopped to free the Orin Nano's unified memory.
2. **Copy the fine-tuning script** (`run_sage_finetune.py`) into the training directory.
3. **Execute the pipeline** asynchronously (up to 1800 s, polled every 15 s) with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries.

The Python script itself runs a **five-stage pipeline**:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation using `chinese-roberta-wwm-ext-large` BERT and `chinese-hubert-base` HuBERT models |
| 2/5 | (Dataset prep continuation) | Processes audio through the pipeline |
| 3/5 | (Intermediate step) | Prepares SoVITS configuration |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32 precision; skips if `raphael_sage_e8*.pth` already exists |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch size 2; uses `gloo` process group backend |

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and encode as 16-bit PCM. Eight specific clips (IDs `0008`–`0161`) are selected from the isolated vocal stems and written into a `train.list` file with pipe-delimited format: `path|experiment_name|language|transcript`.

After training, the script locates the latest `.pth` (SoVITS) and `.ckpt` (GPT) weights in `/opt/gpt-sovits/custom_weights/` and generates an inference config referencing the pretrained BERT and HuBERT model paths.

4. **Restart services** — `gpt-sovits-backend` and `raphael-tts` are restarted with the new weights.
5. **Health check** — waits up to 120 s for port `9880` on `127.0.0.1` to confirm the backend is serving.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper)
├── mine-sage-dataset.yml            → orin-nano (dataset mining)
├── finetune-gpt-sovits.yml          → orin-nano (GPT-SoVITS training)
├── files/
│   └── run_sage_finetune.py         → copied to orin-nano
└── scripts/
    └── mine_and_align_sage.py       → copied to orin-nano
```

### GPU Memory Coordination

Both nodes employ a **stop-before-train** strategy:

- **z170n**: The `run_training.sh` wrapper detects whether `llama-server` is running, pauses it during training, and restores it afterward.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training, then restarts them after weights are written.

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (verified post-training) |
| `raphael-tts` | orin-nano | — | TTS orchestration service |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Data Flow Summary

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                          run_sage_finetune.py (ffmpeg preprocess)
                                              ↓
                          /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                          GPT-SoVITS s2_train.py + s1_train.py
                                              ↓
                          /opt/gpt-sovits/custom_weights/raphael_sage_*.{pth,ckpt}
                                              ↓
                          gpt-sovits-backend restart → port 9880 serving
```

The Piper track follows a similar pattern: raw dataset → `/opt/raphael-train/` → transfer learning from `amy_medium.ckpt` → custom voice model in `/opt/raphael-train/work/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:54 PM EST.*
