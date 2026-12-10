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

## 2. What Each Service/Component Does

### Piper Training Pipeline (`z170n`)

The Piper track fine-tunes a neural TTS voice using the **Piper** framework (rhasspy/piper). A base `en_US-amy-medium` checkpoint is downloaded from HuggingFace and used as the starting point for transfer learning. The pipeline installs a full ML/audio stack into an isolated virtualenv—including `pytorch-lightning`, `librosa`, `soundfile`, `demucs`, `speechbrain`, `faster-whisper`, and `onnxruntime`—then builds the `monotonic_align` Cython extension required by the VITS architecture. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then restarts it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a custom voice model using the **GPT-SoVITS v2** architecture. The `run_sage_finetune.py` script drives a five-stage pipeline:

- **Stage 1** – Extracts phonemes and BERT features from prepared WAV clips using Chinese-RoBERTa and HuBERT pretrained models.
- **Stage 2** – Runs SoVITS (singer/voice encoder) fine-tuning in FP32 mode.
- **Stage 3** – Runs GPT (language model for prosody/timing) fine-tuning.
- **Stage 4** – Exports final weights to `/opt/gpt-sovits/custom_weights/`.
- **Stage 5** – Restarts inference services with the new model.

Input audio clips are sourced from UVR-isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`, processed through `ffmpeg` (highpass filter at 80 Hz, resampled to 32 kHz mono PCM), and listed in a `train.list` manifest.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, which autonomously mines and aligns source audio into clean, transcript-matched clips suitable for fine-tuning.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining and alignment |

### Deployment Flow – Piper (`z170n`)

1. **System deps** – `apt` installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, `curl`, `zip`, `unzip`.
2. **Directory scaffold** – Creates `/opt/raphael-train/`, `work/`, and `base_ckpt/` owned by `maynard`.
3. **Dataset copy** – Transfers `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`) to `z170n`.
4. **Repo clone** – Clones `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + pip** – Installs the full ML stack into `/opt/raphael-train/.venv/`.
6. **Cython build** – Runs `build_monotonic_align.sh` to compile the `core.so` extension.
7. **Checkpoint download** – Fetches `amy_medium.ckpt` (base64-encoded HuggingFace URL) into `base_ckpt/`.
8. **Training wrapper** – Deploys `run_training.sh` which stops `llama-server`, runs training, then restarts inference.

### Deployment Flow – GPT-SoVITS (`orin-nano`)

1. **Stop inference** – Systemd stops `raphael-tts` and `gpt-sovits-backend` to free unified memory.
2. **Copy script** – Deploys `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Run fine-tuning** – Executes the script asynchronously (1800 s timeout, 15 s poll) with CUDA library paths set for aarch64.
4. **Restart inference** – Restarts `gpt-sovits-backend` and `raphael-tts` systemd units.
5. **Health check** – Waits for port **9880** on `127.0.0.1` (GPT-SoVITS backend) to confirm the service is live.

### Key Ports and Services

- **Port 9880** – GPT-SoVITS backend inference endpoint on `orin-nano` (localhost only).
- **Systemd units** – `raphael-tts`, `gpt-sovits-backend` (orin-nano); `llama-server` (z170n, paused during training).

### Data Flow Summary

```
Source Audio → UVR Isolation (orin-nano)
  → /opt/raphael-tts-dataset/isolated/
    → ffmpeg resample → train_sage/wavs/
      → GPT-SoVITS v2 fine-t

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:02 PM EST.*
