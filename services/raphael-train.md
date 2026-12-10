# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node (`IP`) | GPU | Role |
|---|---|---|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training |
| `orin-nano` | Jetson Orin Nano | GPT-SoVITS v2 fine-tuning |
| `worker-01` | — | Dataset WAV source & curation |

### Directory Layout

| Path | Node | Purpose |
|---|---|---|
| `/opt/raphael-train/` | `z170n` | Root of Piper training pipeline |
| `/opt/raphael-train/.venv/` | `z170n` | Python virtualenv (ML/audio stack) |
| `/opt/raphael-train/piper/` | `z170n` | Cloned Piper repo (`master`) |
| `/opt/raphael-train/base_ckpt/` | `z170n` | Base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | `z170n` | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | `orin-nano` | Shared dataset root |
| `/opt/raphael-tts-dataset/isolated/` | `orin-nano` | UVR-isolated vocal stems |
| `/opt/raphael-tts-dataset/train_sage/` | `orin-nano` | Prepared clips, logs, lists |
| `/opt/gpt-sovits/repo/` | `orin-nano` | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | `orin-nano` | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | `orin-nano` | Fine-tuned model weights output |

---

## 2. What Each Service / Component Does

### Piper Training Pipeline (`z170n`)

The `deploy_raphael_train_z170n.yml` playbook installs system-level audio and build dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, etc.), then clones the [Piper](https://github.com/rhasspy/piper.git) repository at `master` into `/opt/raphael-train/piper/`. A dedicated Python virtualenv at `/opt/raphael-train/.venv/` is populated with the full ML/audio stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`. The `piper-train` package is installed in editable mode (`--no-deps`) and its `monotonic_align` Cython extension is compiled via a build script.

A base checkpoint (`amy_medium.ckpt`, an `en_US` female voice at epoch 1999 / step 164000) is downloaded from Hugging Face and stored in `/opt/raphael-train/base_ckpt/`. This serves as the starting point for transfer learning into the custom Raphael voice.

A `run_training.sh` wrapper is deployed that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward—preventing OOM contention on the single GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The `finetune-gpt-sovits.yml` playbook handles the second training track. Before training begins, it **stops two systemd services**—`raphael-tts` and `gpt-sovits-backend`—to free the Jetson Orin Nano's unified memory. It then copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/` and executes it asynchronously (up to 1800 s, polling every 15 s).

The `run_sage_finetune.py` script runs a five-stage pipeline:

1. **Clip preparation** – Reads UVR-isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies a highpass filter at 80 Hz, resamples to 32 kHz mono PCM via `ffmpeg`, and writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** – Uses Chinese RoBERTa and HuBERT pretrained models to extract linguistic features.
3. **SoVITS (s2) fine-tuning** – Trains the acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` weights in FP32.
4. **GPT (s1) fine-tuning** – Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** – Copies final weights to `/opt/gpt-sovits/custom_weights/`.

After training, the playbook **restarts** `gpt-sovits-backend` and `raphael-tts`, then waits up to 120 s for port **9880** to open, confirming the backend is serving with the new weights.

### Dataset Mining & Curation (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys `mine_and_align_sage.py` to `orin-nano` and runs it using the dataset virtualenv at `/opt/raphael-tts-dataset/venv/`. This script autonomously mines and strictly aligns "Great Sage" voice clips for the training set.

The `curate-raphael-refs.yml` playbook handles cross-node dataset streaming: it uses `scp -3` (three-hop relay through the control node) to pull raw WAV files from `worker-01` (`/opt/raphael-tts/dataset/wavs/`) and reference clips from `z170n` (`/opt/raphael-train/work/refs/`) into `orin-nano`'s dataset root.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `curate-raphael-refs.yml` | `orin-nano` | Cross-node WAV streaming |

### Data Flow

1. **Raw WAVs** originate on `worker-01` and are streamed via `scp -3` to `orin-nano:/opt/raphael-tts-dataset/raw/`.
2. **UVR isolation** produces vocal stems in `/opt/raphael-tts-dataset/isolated/`.
3. **`run_sage_finetune.py`** reads isolated stems, prepares clips, and runs the full GPT-SoVITS v2 training sequence.
4. **Fine-tuned weights** land in `/opt/gpt-sovits/custom_weights/` and are picked up by the restarted `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:30 PM EST.*
