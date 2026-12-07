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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output feeds into `/opt/raphael-tts-dataset/isolated/` as UVR-isolated vocal stems.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

A five-stage pipeline executed on `orin-nano`:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation using `chinese-roberta-wwm-ext-large` BERT and `chinese-hubert-base` HuBERT models. Processes 8 curated clips through `ffmpeg` (highpass 80 Hz, resample to 32 kHz mono PCM s16le). |
| 2/5 | Dataset preparation | Configures `s2.json` with pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`) and experiment name `raphael_sage`. |
| 3/5 | (Prep continuation) | Finalizes training list and feature extraction. |
| 4/5 | SoVITS vocoder fine-tuning | 8 epochs, FP32 precision. Skips if `raphael_sage_e8*.pth` already exists in `/opt/gpt-sovits/custom_weights/`. |
| 5/5 | GPT semantic model fine-tuning | 10 epochs, FP32, batch size 2. Saves checkpoints every 5 epochs. Uses `gloo` process group backend (no NCCL on Jetson). |

After training, the script locates the latest `.pth` (SoVITS) and `.ckpt` (GPT) weights and writes an inference config pointing to the pretrained BERT/HuBERT paths.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`: clones the `rhasspy/piper` repo, creates a virtualenv, installs `piper-train` in editable mode, compiles the `monotonic_align` Cython extension, and downloads the `en_US-amy-medium` base checkpoint (epoch 1999, step 164000) from HuggingFace for transfer learning. A `run_training.sh` wrapper script is deployed that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs system deps → creates directories → copies raw dataset zip → clones Piper → builds venv → installs piper-train + Cython extension → downloads base checkpoint → deploys `run_training.sh` |
| `mine-sage-dataset.yml` | `orin-nano` | Copies mining script → executes it → prints summary |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops `raphael-tts` + `gpt-sovits-backend` systemd services → copies `run_sage_finetune.py` → runs 5-stage fine-tuning (async, 1800s timeout, 15s poll) → restarts services → waits for port 9880 |

### Service Coordination

On `orin-nano`, the `finetune-gpt-sovits.yml` playbook explicitly stops two systemd units before training:

- **`raphael-tts`** – the TTS inference service
- **`gpt-sovits-backend`** – the GPT-SoVITS backend (listens on port **9880**)

This frees the Jetson Orin Nano's unified memory for training. After fine-tuning completes, both services are restarted and the playbook waits up to 120 seconds for port 9880 to become available again.

On `z170n`, the `run_training.sh` wrapper detects whether `llama-server` is running and pauses it during Piper training to avoid VRAM contention on the GTX 1080 Ti.

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                    run_sage_finetune.py (ffmpeg prep + 5-stage training)
                                              ↓
                    /opt/gpt-sovits/custom_weights/raphael_sage_e*.pth  (SoVITS)
                    /opt/gpt-sovits/custom_weights/raphael_sage-e*.ckpt (GPT)
                                              ↓
                    Inference config written → gpt-sovits-backend restarts with new weights
```

### Key Ports and Paths

| Item | Value |
|------|-------|
| GPT-SoVITS backend port | `9880` (localhost) |
| Training experiment name | `raphael_sage` |
| SoVITS pretrained base | `s2G2333k.pth` / `s2D2333k.pth` |
| GPT pretrained base | `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` |
| Piper base checkpoint | `amy_medium.ckpt` (HuggingFace, base64-encoded URL) |
| Training user | `maynard` (default `ansible_user`) |
| CUDA libs (orin-nano) | `/usr/local/cuda-12.6/` + pip-installed `nvidia/cudss`, `nvidia/cusparselt` |

### Idempotency Guards

- The Piper Cython build uses `creates:` to skip if `core.so` already exists.
- The base checkpoint download uses `creates:` to skip if `amy_medium.ckpt` exists.
- SoVITS stage 4 skips if `raphael_sage_e8*.pth` is already present.
- The fine-tuning task runs `async: 1800` with `poll: 15` to handle long-running GPU work without blocking Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:24 AM EST.*
