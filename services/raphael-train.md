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

The Piper track fine-tunes a neural TTS voice using the **Piper** framework (rhasspy/piper). It starts from a pre-trained `en_US-amy-medium` checkpoint (epoch 1999, step 164 000) downloaded from HuggingFace and performs transfer learning on a custom dataset. The pipeline installs a full ML/audio stack—PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, onnxruntime—inside an isolated virtualenv. A Cython extension (`monotonic_align`) is compiled from source for VITS alignment. A wrapper script (`run_training.sh`) intelligently pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track fine-tunes a **v2** voice model using the Great Sage character dataset. The process is orchestrated by `run_sage_finetune.py`, which executes a five-stage pipeline:

- **[1/5] Phoneme & BERT feature extraction** – Runs text/BERT preprocessing using Chinese-RoBERTa and Chinese-HuBERT pretrained models.
- **[2/5] SoVITS (s2) training** – Fine-tunes the SoVITS singing/voice synthesis model from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
- **[3/5] GPT (s1) training** – Fine-tunes the GPT-based prosody model from `s1bert25hz-5kh-longer` checkpoint.
- **[4/5] Weight export** – Copies final weights to `/opt/gpt-sovits/custom_weights/`.
- **[5/5] Service restart** – Triggers inference service restart via systemd.

Audio preprocessing uses `ffmpeg` to highpass-filter at 80 Hz, resample to 32 kHz mono, and convert to PCM S16LE. The dataset consists of 8 isolated vocal clips from the Great Sage character, sourced from UVR-MDX-NET-Inst_HQ_3 separations.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, an autonomous script that extracts and aligns transcript-matched vocal clips from source audio. It runs inside a dedicated dataset virtualenv at `/opt/raphael-tts-dataset/venv/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 fine-tuning |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Deployment Flow – Piper (`z170n`)

1. **System deps** – `apt` installs ffmpeg, espeak-ng, libsndfile, python3-venv, build-essential, git, curl.
2. **Directory scaffold** – Creates `/opt/raphael-train/{work,base_ckpt}` owned by `maynard`.
3. **Dataset copy** – Pushes `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`).
4. **Repo clone** – Clones `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv** – Creates `.venv` and installs the full ML/audio stack via pip.
6. **Piper-train install** – Installs `piper-train` in editable mode (`--no-deps`) and compiles the `monotonic_align` Cython `.so` extension.
7. **Checkpoint download** – Fetches `amy_medium.ckpt` from HuggingFace (base64-encoded URL) into `base_ckpt/`.
8. **Training wrapper** – Deploys `run_training.sh` which pauses `llama-server` before training and resumes it after.

### Deployment Flow – GPT-SoVITS (`orin-nano`)

1. **Stop inference** – Systemd stops `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Copy script** – Pushes `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Run fine-tuning** – Executes the 5-stage pipeline asynchronously (1800 s timeout, 15 s poll) with `LD_LIBRARY_PATH` set for CUDA 12.6 on aarch64.
4. **Restart services** – Restarts `gpt-sovits-backend` and `raphael-tts` with new weights.
5. **Health check** – Waits for port **9880** on `127.0.0.1` (GPT-SoVITS backend) with a 120 s timeout.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS inference backend on `orin-nano` (localhost only).
- **Systemd units** – `raphael-tts`, `g

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:01 PM EST.*
