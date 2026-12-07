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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals via UVR (producing files like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav` in the `isolated/` directory), and performs strict transcript alignment so each clip is paired with its ground-truth text. The playbook captures stdout and prints a mining summary for operator review.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** — installs audio codecs and build tools.
2. **Directory scaffold** — creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Raw dataset** — copies `raw_dataset.zip` from the control node (`ai-master`) to z170n.
4. **Piper clone** — fetches the `master` branch of `rhasspy/piper` into `/opt/raphael-train/piper/`.
5. **Virtualenv** — creates `.venv/` with the full ML/audio stack.
6. **piper-train install** — installs in editable mode (`--no-deps`) and compiles the `monotonic_align` Cython extension (guarded by a `creates:` check on `core.so`).
7. **Base checkpoint** — downloads `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL for transfer learning.
8. **Runner wrapper** — deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference** — the playbook stops `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory.
2. **Deploy script** — copies `run_sage_finetune.py` into the training directory.
3. **Execute training** — runs the script with `LD_LIBRARY_PATH` set for CUDA 12.6 on aarch64, as an async task (1800 s timeout, 15 s poll).
4. **Restart inference** — restarts both services with the new weights.
5. **Health check** — waits for port `9880` (GPT-SoVITS backend) to open within 120 s.

The Python script itself executes a five-stage pipeline:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation with `is_half=False` (FP32), using `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT |
| 2/5 | (Prep continuation) | Processes 8 curated "Great Sage" voice clips, resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter |
| 3/5 | (Config) | Writes `s2_raphael.json` SoVITS config |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32; skips if `raphael_sage_e8*.pth` already exists |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch size 2, saves every 5 epochs; uses `gloo` process group backend |

After training, the script locates the latest `.pth` (SoVITS) and `.ckpt` (GPT) weights in `/opt/gpt-sovits/custom_weights/` and writes an inference config referencing the pretrained BERT and HuBERT paths.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → Piper env on z170n
├── mine-sage-dataset.yml            → Dataset mining on orin-nano
├── finetune-gpt-sovits.yml          → GPT-SoVITS training on orin-nano
├── files/
│   └── run_sage_finetune.py         → 5-stage training script
└── scripts/
    └── mine_and_align_sage.py       → Autonomous miner/aligner
```

### GPU Memory Coordination

Both nodes run inference services that compete with training for GPU memory:

- **z170n**: `run_training.sh` detects whether `llama-server` is active, pauses it during training, and resumes it afterward.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` via `systemd` before training, then restarts them and waits for port **9880** to confirm the backend is healthy.

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                        run_sage_finetune.py (ffmpeg resample + list)
                                              ↓
                        /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                        GPT-SoVITS prep → phonemes + BERT/HuBERT features
                                              ↓
                        SoVITS vocoder (8 ep) → custom_weights/raphael_sage_e8*.pth
                        GPT semantic (10 ep)  → custom_weights/raphael_sage-e*.ckpt
                                              ↓
                        gpt-sovits-backend restarts, loads new weights on port 9880
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference with fine-tuned weights |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- Piper Cython build: `creates:` check on `core.so`.
- Base checkpoint download: `creates:` check on `amy_medium.ckpt`.
- SoVITS training: skips stage 4/5 if `raphael_sage_e8*.pth` already exists in `WEIGHTS_DIR`.

This design ensures the pipeline can be re-run safely without redundant work, while the service stop/restart pattern prevents OOM kills on memory-constrained hardware.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:04 PM EST.*
