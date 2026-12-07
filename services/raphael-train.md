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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines source audio, isolates vocals (UVR), and produces strict transcript-aligned clips. Output is printed as a summary for operator review.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio codecs and build tools.
2. **Directory scaffolding** – creates `/opt/raphael-train/{work,base_ckpt}`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) via `ansible.builtin.copy`.
4. **Repo clone** – fetches `rhasspy/piper` at `master`.
5. **Virtualenv + pip** – installs the full ML/audio stack.
6. **Editable install + Cython** – runs `pip install --no-deps -e .` inside `piper/src/python`, then compiles the `monotonic_align` C extension (guarded by a `creates:` check on `core.so`).
7. **Base checkpoint** – downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face via a base64-encoded URL.
8. **Runner wrapper** – deploys `run_training.sh`, a bash script that pauses `llama-server` before training and resumes it afterward to avoid GPU memory contention on the shared 1080 Ti.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook:

1. **Stops inference** – halts `raphael-tts` and `gpt-sovits-backend` systemd units to free unified memory.
2. **Copies** `run_sage_finetune.py` into the training directory.
3. **Executes** the script asynchronously (30-minute timeout, 15-second poll) with a custom `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA pip-installed libraries.
4. **Restarts** both inference services with the new weights.
5. **Waits** for port `9880` (GPT-SoVITS backend) to become available within 120 seconds.

The Python script (`run_sage_finetune.py`) performs a five-stage pipeline:

| Stage | Action |
|-------|--------|
| 1/5 | Extract phonemes & BERT features (text preprocessing) |
| 2/5 | Extract HuBERT features (audio encoding) |
| 3/5 | Prepare SoVITS training config (`s2_raphael.json`) |
| 4/5 | Fine-tune SoVITS vocoder – 8 epochs, FP32 |
| 5/5 | Fine-tune GPT semantic model – 10 epochs, FP32, batch size 2 |

Each stage uses pretrained models from `gsv-v2final-pretrained/` (SoVITS generator `s2G2333k.pth`, discriminator `s2D2333k.pth`, GPT checkpoint `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) plus BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`). Audio clips are preprocessed with `ffmpeg` (highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE). Trained weights land in `/opt/gpt-sovits/custom_weights/` as `raphael_sage_e*.pth` (SoVITS) and `raphael_sage-e*.ckpt` (GPT).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper)
├── mine-sage-dataset.yml            → orin-nano (mining)
├── finetune-gpt-sovits.yml          → orin-nano (fine-tuning)
├── files/
│   └── run_sage_finetune.py         → copied to orin-nano
└── scripts/
    └── mine_and_align_sage.py       → copied to orin-nano
```

### GPU Memory Coordination

| Node | Contention Risk | Mitigation |
|------|----------------|------------|
| `z170n` | `llama-server` shares the 1080 Ti | `run_training.sh` stops `llama-server` before training, restarts after |
| `orin-nano` | Unified memory shared by all services | Playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units, then restarts them post-training |

### Data Flow Summary

```
raw_dataset.zip ──copy──▶ z170n:/opt/raphael-train/
                              │
                              ▼ (Piper transfer learning)
                         amy_medium.ckpt + work/

Source audio ──mine_and_align_sage.py──▶ /opt/raphael-tts-dataset/isolated/
                                              │
                                              ▼ (ffmpeg preprocess)
                                         train_sage/wavs/ + train.list
                                              │
                                              ▼ (run_sage_finetune.py)
                                         custom_weights/raphael_sage_*.{pth,ckpt}
                                              │
                                              ▼ (systemd restart)
                                         raphael-tts :9880 (inference)
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference server (GPT-SoVITS) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend weights |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- **z170n**: `creates:` checks on `core.so` (Cython extension) and `amy_medium.ckpt` prevent redundant rebuilds/downloads.
- **orin-nano**: `run_sage_finetune.py` checks for existing `raphael_sage_e8*.pth` before launching SoVITS training, skipping if weights already exist.
- **finetune-gpt-sovits.yml**: Uses `async: 1800` / `poll: 15` so long-running training doesn't block the Ansible connection, and `wait_for` on port 9880 confirms service recovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:56 PM EST.*
