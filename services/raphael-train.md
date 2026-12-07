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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `debug` on `miner_out.stdout_lines`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper transfer-learning environment on `z170n`:

1. **System deps** – installs audio codecs and build tools.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to z170n.
4. **Piper clone** – fetches `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + ML stack** – creates `.venv` and installs all dependencies.
6. **Editable install + Cython build** – installs `piper-train` with `--no-deps` and compiles the `monotonic_align` C extension (guarded by a `creates:` check for `core.so`).
7. **Base checkpoint download** – retrieves `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL.
8. **Training wrapper** – deploys `run_training.sh`, a script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** – halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory.
2. **Copy and execute** – deploys `run_sage_finetune.py` into the training directory and runs it asynchronously (30-minute timeout, 15-second poll interval) with explicit `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64.
3. **Restart services** – brings `gpt-sovits-backend` and `raphael-tts` back up with the new weights.
4. **Health check** – waits for port `9880` on `127.0.0.1` (up to 120 seconds) to confirm the backend is serving.

The Python script itself executes a five-stage pipeline:

| Stage | Action | Key Details |
|-------|--------|-------------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data-prep with `is_half=False` (FP32), version `v2` |
| 2/5 | (Intermediate prep) | Continues dataset preparation |
| 3/5 | (Intermediate prep) | Continues dataset preparation |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32; skips if `raphael_sage_e8*.pth` already exists |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch_size 2, saves every 5 epochs |

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and encode as `pcm_s16le`. Eight curated clips (IDs `0008`–`0161`) are drawn from UVR-isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper pipeline)
├── mine-sage-dataset.yml            → orin-nano (dataset mining)
├── finetune-gpt-sovits.yml          → orin-nano (GPT-SoVITS training)
├── files/
│   └── run_sage_finetune.py         → copied to orin-nano at runtime
└── scripts/
    └── mine_and_align_sage.py       → copied to orin-nano at runtime
```

### GPU Memory Coordination

Both nodes run inference services that compete with training for GPU memory:

- **z170n**: `run_training.sh` detects whether `llama-server` is active, pauses it during training, and resumes it afterward.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` via `systemd` before training, then restarts them and waits for port 9880.

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                          run_sage_finetune.py (ffmpeg preprocess)
                                              ↓
                          /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                          GPT-SoVITS s2_train.py → custom_weights/*.pth
                          GPT-SoVITS s1_train.py → custom_weights/*.ckpt
                                              ↓
                          gpt-sovits-backend loads new weights on restart
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference serving |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- Piper Cython build: `creates:` check on `core.so`.
- Checkpoint download: `creates:` check on `amy_medium.ckpt`.
- SoVITS training: skips stage 4/5 if `raphael_sage_e8*.pth` already exists in `WEIGHTS_DIR`.
- GPT-SoVITS training runs with `async: 1800` / `poll: 15` to avoid blocking the Ansible control node during long GPU sessions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:56 AM EST.*
