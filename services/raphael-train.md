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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary for operator review.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio codecs, build tools, and Python headers.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** – fetches the `master` branch of `rhasspy/piper` into `/opt/raphael-train/piper/`.
5. **Virtualenv + ML stack** – installs all dependencies into an isolated `.venv`.
6. **Editable install + Cython build** – installs `piper-train` with `--no-deps` and compiles the `monotonic_align` C extension (required for VITS alignment).
7. **Base checkpoint download** – retrieves `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL for transfer learning.
8. **Training wrapper** – deploys `run_training.sh`, a script that pauses `llama-server` before training starts and resumes it afterward, preventing GPU memory contention on the shared 1080 Ti.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** – halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory.
2. **Deploy script** – copies `run_sage_finetune.py` into the training directory.
3. **Execute fine-tuning** – runs the Python script with `LD_LIBRARY_PATH` set for CUDA 12.6 on aarch64. The script performs five stages:
   - **[1/5] Phoneme & BERT feature extraction** – prepares text/wav inputs using pretrained Chinese-RoBERTa and HuBERT models.
   - **[2/5] Dataset preparation** – processes audio clips (highpass filter at 80 Hz, resampled to 32 kHz mono PCM s16le) and writes `train.list`.
   - **[3/5] SoVITS vocoder fine-tuning** – trains the SoVITS stage-2 model for 8 epochs in FP32 using pretrained `s2G2333k.pth` and `s2D2333k.pth`.
   - **[4/5] GPT semantic model fine-tuning** – trains stage-1 for 10 epochs, batch size 2, FP32 precision, saving checkpoints every 5 epochs.
   - **[5/5] Weight collection** – locates latest `.pth` (SoVITS) and `.ckpt` (GPT) weights in `/opt/gpt-sovits/custom_weights/`.
4. **Restart inference** – restarts `gpt-sovits-backend` and `raphael-tts` with the new weights.
5. **Health check** – waits up to 120 s for port `9880` on `127.0.0.1` to confirm the backend is serving.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Trigger |
|----------|--------|---------|
| `deploy_raphael_train_z170n.yml` | `z170n` (via `target_worker` var) | Manual or scheduled |
| `mine-sage-dataset.yml` | `orin-nano` | Before fine-tuning |
| `finetune-gpt-sovits.yml` | `orin-nano` | After dataset mining |

### GPU Memory Coordination

Both nodes run inference services that compete with training for VRAM:

- **z170n**: `run_training.sh` detects whether `llama-server` is active, stops it, runs Piper training, then restarts it.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` via `systemd` before training, then restarts them and waits for port 9880.

### Data Flow

```
Source audio → mine_and_align_sage.py (orin-nano)
    → /opt/raphael-tts-dataset/isolated/ (UVR vocal stems)
    → run_sage_finetune.py (ffmpeg preprocessing → train.list)
    → GPT-SoVITS s2 + s1 training
    → /opt/gpt-sovits/custom_weights/ (raphael_sage_e*.pth, raphael_sage-e*.ckpt)
    → gpt-sovits-backend loads weights on restart (port 9880)
```

For Piper on z170n:

```
raw_dataset.zip → /opt/raphael-train/
    → piper-train (editable install) + amy_medium.ckpt base
    → transfer learning in /opt/raphael-train/work/
    → custom .ckpt voice model
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference serving fine-tuned weights |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency and Safety

- The `deploy_raphael_train_z170n.yml` playbook uses `creates:` guards on the Cython build and checkpoint download to avoid redundant work.
- `run_sage_finetune.py` checks for existing SoVITS weights (`raphael_sage_e8*.pth`) and skips retraining if found.
- The fine-tuning step runs asynchronously (`async: 1800`, `poll: 15`) to avoid Ansible timeout on long GPU jobs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:43 UTC.*
