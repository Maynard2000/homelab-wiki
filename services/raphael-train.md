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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output feeds directly into the fine-tuning stage.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio codecs and build tools.
2. **Directory scaffold** – creates `/opt/raphael-train/{work,base_ckpt}`.
3. **Raw dataset** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** – fetches `https://github.com/rhasspy/piper.git` at `master`.
5. **Virtualenv + pip** – installs the full ML/audio stack.
6. **piper-train editable install** – installs from source with `--no-deps`, then compiles the `monotonic_align` Cython extension (required for VITS alignment).
7. **Base checkpoint** – downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face via a base64-encoded URL for transfer learning.
8. **Runner wrapper** – deploys `run_training.sh`, a script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
2. **Copies** `run_sage_finetune.py` into the training directory.
3. **Executes** the script with CUDA library paths set for aarch64/CUDA 12.6, running async with a 30-minute timeout.
4. **Restarts** inference services with the new weights.
5. **Waits** for the GPT-SoVITS backend to bind port **9880** (120 s timeout).

The Python script (`run_sage_finetune.py`) executes a five-stage pipeline:

| Stage | Action |
|-------|--------|
| 1/5 | Extract phonemes & BERT features from 8 curated "Great Sage" voice clips |
| 2/5 | Prepare SoVITS vocoder training config (`s2_raphael.json`) |
| 3/5 | (Data preparation / feature extraction) |
| 4/5 | Fine-tune SoVITS vocoder – 8 epochs, FP32 |
| 5/5 | Fine-tune GPT semantic model – 10 epochs, FP32, batch size 2 |

Each clip is preprocessed with `ffmpeg` (highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE) before training. Pretrained models used: `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, plus Chinese RoBERTa and HuBERT embeddings.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper)
├── mine-sage-dataset.yml            → orin-nano (mining)
├── finetune-gpt-sovits.yml          → orin-nano (fine-tuning)
└── files/
    └── run_sage_finetune.py         → deployed to orin-nano
```

### GPU Memory Coordination

| Node | Mechanism | Detail |
|------|-----------|--------|
| `z170n` | `run_training.sh` wrapper | Detects if `llama-server` is running, pauses it during training, resumes after |
| `orin-nano` | Ansible `systemd` tasks | Stops `raphael-tts` and `gpt-sovits-backend` before training; restarts after |

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                          run_sage_finetune.py (ffmpeg preprocess)
                                              ↓
                          /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                          GPT-SoVITS training (5 stages)
                                              ↓
                          /opt/gpt-sovits/custom_weights/
                                              ↓
                          gpt-sovits-backend restarts, loads new weights
                                              ↓
                          Port 9880 available for inference
```

### Key Ports and Services

| Service | Port | Node | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | 9880 | orin-nano | TTS inference API |
| `raphael-tts` | — | orin-nano | Frontend TTS service |
| `llama-server` | — | z170n | LLM inference (paused during Piper training) |

### Idempotency Guards

- The `monotonic_align` build uses a `creates:` guard checking for `core.so`.
- The base checkpoint download uses `creates:` for `amy_medium.ckpt`.
- The fine-tuning script skips SoVITS training if `raphael_sage_e8*.pth` already exists in `WEIGHTS_DIR`.
- The GPT-SoVITS backend restart includes a `wait_for` task on port 9880 to confirm readiness.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:31 AM EST.*
