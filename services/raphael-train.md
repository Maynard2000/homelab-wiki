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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local venv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `debug` on `miner_out.stdout_lines`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

A full-stack Ansible playbook that provisions `z170n` end-to-end:

1. **System deps** – installs audio/build packages via `apt`.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, `base_ckpt/` owned by the training user (`maynard` by default).
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Repo clone** – fetches `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Venv + ML stack** – creates `.venv` and installs all Python dependencies.
6. **Editable install + Cython build** – runs `pip install --no-deps -e .` inside `piper/src/python`, then compiles the `monotonic_align` C extension (guarded by a `creates:` check for `core.so`).
7. **Base checkpoint download** – decodes a base64-encoded HuggingFace URL and downloads `amy_medium.ckpt` (epoch 1999, step 164000) for transfer learning.
8. **GPU-aware runner wrapper** – deploys `run_training.sh` that detects whether `llama-server` is running, pauses it during training to free VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

The Ansible playbook handles service lifecycle; the Python script handles the actual five-stage training:

**Playbook steps:**
1. Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory.
2. Copies `run_sage_finetune.py` to the training directory.
3. Runs the script asynchronously (30-minute timeout, 15-second poll) with explicit `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64.
4. Restarts both services with fine-tuned weights.
5. Waits for the GPT-SoVITS backend to open on port **9880** (120-second timeout).

**`run_sage_finetune.py` – five-stage pipeline:**

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation with BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) pretrained models |
| 2/5 | (Data prep continuation) | Processes 8 Great Sage voice clips through UVR-isolated stems |
| 3/5 | (Intermediate prep) | Generates training list with text transcriptions |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32, using `s2_train.py` with pretrained `s2G2333k.pth` / `s2D2333k.pth` |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch size 2, using `s1_train.py` with pretrained `s1bert25hz-5kh-longer` checkpoint |

The script processes 8 specific clips (IDs `0008`–`0161`), each containing Great Sage dialogue lines. Audio is preprocessed with `ffmpeg`: highpass at 80 Hz, resampled to 32 kHz mono, PCM S16LE encoding. Weights are saved to `/opt/gpt-sovits/custom_weights/` with idempotency checks (skips SoVITS stage if `raphael_sage_e8*.pth` already exists).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → provisions z170n (Piper)
├── mine-sage-dataset.yml            → runs dataset mining on orin-nano
├── finetune-gpt-sovits.yml          → orchestrates GPT-SoVITS training on orin-nano
├── files/
│   └── run_sage_finetune.py         → 5-stage training script
└── scripts/
    └── mine_and_align_sage.py       → autonomous dataset miner
```

### GPU Memory Coordination

Both nodes employ service-pause strategies to avoid VRAM contention:

- **z170n**: `run_training.sh` checks for a running `llama-server` process, pauses it during Piper training, then resumes it.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training, then restarts them after weights are written.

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
                              gpt-sovits-backend restarts on port 9880
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | Inference API serving fine-tuned weights |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency and Safety

- The Piper playbook uses `creates:` guards on the Cython `.so` file and checkpoint download to prevent redundant work.
- `run_sage_finetune.py` checks for existing SoVITS weights before retraining.
- The GPT-SoVITS playbook uses `async: 1800` / `poll: 15` to avoid Ansible timeout on long-running training.
- All operations run as user `maynard` with `become: true` for system-level tasks only.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:17 AM EST.*
