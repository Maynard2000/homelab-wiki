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

1. **System deps** – installs audio codecs, build tools, and Python headers via `apt`.
2. **Directory scaffold** – creates `/opt/raphael-train/{work,base_ckpt}` owned by the training user.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** – fetches `https://github.com/rhasspy/piper.git` at `master`.
5. **Virtualenv + ML stack** – creates `.venv` and installs all dependencies via `pip`.
6. **Editable install + Cython build** – installs `piper-train` with `--no-deps` and compiles the `monotonic_align` C extension (required for VITS alignment).
7. **Base checkpoint download** – retrieves `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace as the transfer-learning starting point.
8. **Training wrapper** – deploys `run_training.sh`, a script that pauses `llama-server` before training and resumes it afterward to prevent GPU OOM on the shared 1080 Ti.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free unified memory, then executes `run_sage_finetune.py` asynchronously (30-minute timeout, 15-second poll). The Python script performs a five-stage pipeline:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Phoneme & BERT feature extraction | Runs GPT-SoVITS data-prep with `chinese-roberta-wwm-ext-large` BERT and `chinese-hubert-base` HuBERT |
| 2/5 | (Implicit) Feature validation | Prepares experiment directory under `train_sage/logs/raphael_sage/` |
| 3/5 | SoVITS vocoder fine-tuning | 8 epochs, FP32, using pretrained `s2G2333k.pth` / `s2D2333k.pth`; skips if `raphael_sage_e8*.pth` already exists |
| 4/5 | GPT semantic model fine-tuning | 10 epochs, FP32, batch size 2, using pretrained `s1bert25hz-5kh-longer` checkpoint; saves weights to `/opt/gpt-sovits/custom_weights/` |
| 5/5 | Inference config generation | Writes inference config referencing latest `.pth` and `.ckpt` weights |

After training, the playbook restarts `gpt-sovits-backend` and `raphael-tts`, then waits for port **9880** to open (120-second timeout).

### Training Clips

The fine-tuning uses eight specific clips (IDs `0008`–`0161`) from the isolated vocal stems. Each clip is processed through `ffmpeg` with an 80 Hz highpass filter, resampled to 32 kHz mono PCM S16LE, and written to `train_sage/wavs/` with a pipe-delimited training list entry.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → Piper env on z170n
├── mine-sage-dataset.yml            → Dataset mining on orin-nano
├── finetune-gpt-sovits.yml          → GPT-SoVITS training on orin-nano
└── files/
    └── run_sage_finetune.py         → 5-stage training script
```

### Service Coordination

| Concern | Mechanism |
|---------|-----------|
| GPU memory contention (z170n) | `run_training.sh` stops `llama-server` before Piper training, restarts after |
| GPU memory contention (orin-nano) | `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` systemd units |
| Post-training restart | Playbook restarts both services, then `wait_for` port 9880 |
| Idempotent weight saving | Script checks for existing `raphael_sage_e8*.pth` before retraining SoVITS |
| Process group backend | Script patches config to use `gloo` (CPU-based) instead of `nccl` for single-GPU Orin Nano |

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              run_sage_finetune.py (ffmpeg prep)
                                              ↓
                              train_sage/wavs/ + train.list
                                              ↓
                    GPT-SoVITS prep → BERT/HuBERT features → logs/raphael_sage/
                                              ↓
                    s2_train.py (SoVITS vocoder) → custom_weights/raphael_sage_e8*.pth
                    s1_train.py (GPT semantic)   → custom_weights/raphael_sage-e*.ckpt
                                              ↓
                    gpt-sovits-backend loads weights → port 9880 → raphael-tts
```

### Key Ports and Units

| Item | Node | Detail |
|------|------|--------|
| `raphael-tts` | orin-nano | systemd service; TTS inference front-end |
| `gpt-sovits-backend` | orin-nano | systemd service; GPT-SoVITS inference on port **9880** |
| `llama-server` | z170n | LLM inference; paused during Piper training to free VRAM |
| Port 9880 | orin-nano | GPT-SoVITS backend API; playbook waits for this after restart |

### Execution Model

All training is **on-demand via Ansible**, not scheduled. The `finetune-gpt-sovits.yml` playbook runs the training script asynchronously (`async: 1800`, `poll: 15`) so the Ansible controller doesn't block indefinitely. The Piper pipeline on `z170n` is deployed as a self-contained environment; the actual training invocation happens through `run_training.sh` which the operator triggers manually or via a separate playbook task. Both pipelines are fully reproducible from the `homelab-iac` repository with no manual steps beyond running the playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:38 AM EST.*
