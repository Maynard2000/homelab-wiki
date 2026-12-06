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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local venv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `ansible.builtin.debug`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio/build packages via `apt`.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Repo clone** – fetches `rhasspy/piper` at `master`.
5. **Virtualenv** – creates `.venv` and installs the ML/audio stack via `pip`.
6. **Editable install** – installs `piper-train` with `--no-deps` and compiles the `monotonic_align` Cython extension (idempotent via `creates:` guard).
7. **Base checkpoint** – downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face via a base64-encoded URL.
8. **Runner wrapper** – deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
2. **Copies** `run_sage_finetune.py` into the training directory.
3. **Executes** the script asynchronously (up to 1800 s, polling every 15 s) with a custom `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries.
4. **Restarts** both inference services with the new weights.
5. **Waits** for port `9880` (GPT-SoVITS backend) to become available (120 s timeout).

The Python script (`run_sage_finetune.py`) performs a five-stage pipeline:

| Stage | Action |
|-------|--------|
| 1/5 | Extract phonemes & BERT features from 8 curated clips (highpass-filtered, resampled to 32 kHz mono PCM) |
| 2/5 | (Dataset preparation continues) |
| 3/5 | (Feature extraction finalization) |
| 4/5 | Fine-tune **SoVITS vocoder** – 8 epochs, FP32, using pretrained `s2G2333k.pth` / `s2D2333k.pth` |
| 5/5 | Fine-tune **GPT semantic model** – 10 epochs, FP32, batch size 2, using pretrained `s1bert25hz-5kh-longer` checkpoint |

After training, the script locates the latest `.pth` (SoVITS) and `.ckpt` (GPT) weights in `/opt/gpt-sovits/custom_weights/` and writes an inference config referencing BERT and HuBERT pretrained model paths.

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

| Node | Contention Risk | Mitigation |
|------|----------------|------------|
| `z170n` | `llama-server` shares the 1080 Ti | `run_training.sh` stops `llama-server` before training, restarts after |
| `orin-nano` | `raphael-tts` + `gpt-sovits-backend` share unified memory | Playbook explicitly stops both systemd units, runs training, then restarts them |

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (waited on post-training) |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Data Flow Summary

1. **Mining** (`mine_and_align_sage.py`) produces isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
2. **Preparation** (`run_sage_finetune.py`) selects 8 curated clips, applies `ffmpeg` highpass + resample, writes `train.list` with pipe-delimited metadata (`path|speaker|lang|text`).
3. **Training** runs SoVITS vocoder first (8 epochs), then GPT semantic model (10 epochs), both in FP32 to maximize quality on the Orin Nano.
4. **Deployment** – the playbook restarts inference services, which pick up the new weights from `/opt/gpt-sovits/custom_weights/`, and confirms readiness via port 9880 health check.

### Idempotency and Safety

- The Piper playbook uses `creates:` guards on the Cython `.so` file and checkpoint download, making re-runs safe.
- The GPT-SoVITS script checks for existing `raphael_sage_e8*.pth` weights and skips SoVITS training if already present.
- All training runs are async with a hard timeout (1800 s), preventing runaway GPU occupation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:32 UTC.*
