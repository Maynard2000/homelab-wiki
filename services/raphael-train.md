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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local venv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals (UVR), and produces strict transcript-aligned training lists. Output lands in `/opt/raphael-tts-dataset/isolated/` as vocal stems named `raphael_{clip_id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

This is the core training pipeline on `orin-nano`. It executes a five-stage process:

1. **Clip Preparation** – Selects 8 verified Great Sage dialogue clips, applies `ffmpeg` highpass filtering at 80 Hz, resamples to 32 kHz mono PCM S16LE, and writes a `train.list` file mapping each WAV to its transcript text.
2. **Phoneme & BERT Feature Extraction** – Runs GPT-SoVITS data-prep scripts to extract phoneme sequences and BERT/HuBERT features using pretrained models (`chinese-roberta-wwm-ext-large`, `chinese-hubert-base`).
3. **SoVITS Vocoder Fine-Tuning (Stage 2)** – Trains the vocoder for 8 epochs in FP32 precision using `s2_train.py` with pretrained weights `s2G2333k.pth` / `s2D2333k.pth`. Outputs `.pth` weights to `/opt/gpt-sovits/custom_weights/`.
4. **GPT Semantic Model Fine-Tuning (Stage 1)** – Trains the GPT semantic model for 10 epochs, batch size 2, FP32 precision, saving every 5 epochs. Uses pretrained checkpoint `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`. Outputs `.ckpt` weights.
5. **Inference Config Generation** – Writes an inference config referencing the latest trained weights for both stages.

The script uses `nccl` or `gloo` as the process group backend depending on availability, and sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` subdirectory.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`: clones the Piper repo, creates a virtualenv, installs `piper-train` in editable mode, compiles the `monotonic_align` Cython extension, and downloads the `en_US-amy-medium` base checkpoint (epoch 1999, step 164000) from HuggingFace for transfer learning. A `run_training.sh` wrapper script is deployed that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Execution Flow

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs deps, clones repo, builds venv, downloads checkpoint, deploys `run_training.sh` |
| `mine-sage-dataset.yml` | `orin-nano` | Copies miner script, runs dataset mining/alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs 5-stage fine-tune, restarts services |

### Service Coordination on `orin-nano`

The `finetune-gpt-sovits.yml` playbook explicitly manages systemd services to avoid memory contention on the Orin Nano's unified memory architecture:

1. **Stop** `raphael-tts` and `gpt-sovits-backend` systemd units before training begins.
2. **Run** the fine-tuning script asynchronously (up to 1800 seconds, polling every 15 seconds).
3. **Restart** both services after training completes.
4. **Wait** for `gpt-sovits-backend` to bind port **9880** on `127.0.0.1` (timeout: 120s), confirming the inference server is healthy with new weights.

### GPU Memory Management on `z170n`

The `run_training.sh` wrapper detects whether `llama-server` is running, pauses it during Piper training, and resumes it afterward—preventing OOM on the 11 GB GTX 1080 Ti.

### Data Flow Summary

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                    run_sage_finetune.py (ffmpeg prep + train.list)
                                              ↓
                    /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    GPT-SoVITS Stage 2 (SoVITS vocoder) → custom_weights/*.pth
                    GPT-SoVITS Stage 1 (GPT semantic)   → custom_weights/*.ckpt
                                              ↓
                    gpt-sovits-backend restarts on :9880 with new weights
```

### Environment Details

- **LD_LIBRARY_PATH** on `orin-nano` includes CUDA 12.6 paths for `aarch64-linux`, plus NVIDIA cuDSS and cuSPARSE LT libraries from the venv.
- **Checkpoint URL** for Piper is base64-encoded in the playbook (`ckpt_url_b64`) and decoded at runtime via `base64 -d`.
- **Idempotency**: The Piper playbook uses `creates:` guards on the Cython `.so` file and checkpoint download. The fine-tuning script skips SoVITS training if `raphael_sage_e8*.pth` already exists in the weights directory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:36 UTC.*
