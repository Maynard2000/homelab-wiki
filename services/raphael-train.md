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

The Piper track fine-tunes a neural TTS voice using the **Piper** framework (by rhasspy). It starts from a pre-trained base checkpoint (`amy_medium.ckpt` — an en-US female voice at epoch 1999, step 164000) and performs **transfer learning** on a custom dataset of voice samples. The pipeline installs a full ML/audio stack including `librosa`, `soundfile`, `demucs` (source separation), `speechbrain`, `faster-whisper` (ASR), and `pytorch-lightning`. A custom Cython extension (`monotonic_align`) is compiled for the VITS alignment loss. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then restarts it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track fine-tunes a **v2** voice model on curated "Great Sage" voice clips. The pipeline script `run_sage_finetune.py` executes a five-stage process:

1. **Audio preparation** — UVR-isolated vocal stems are high-pass filtered (80 Hz), resampled to 32 kHz mono PCM, and written to a training manifest (`train.list`).
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT phoneme representations.
3. **SoVITS (S2) fine-tuning** — Trains the acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints in FP32.
4. **GPT (S1) fine-tuning** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, which autonomously extracts and aligns Great Sage voice clips from source media, producing the isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset extraction & alignment |

### Deployment Flow — Piper (`z170n`)

1. **System deps** — `apt` installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, etc.
2. **Directory scaffold** — Creates `/opt/raphael-train/{work,base_ckpt}` owned by `maynard`.
3. **Dataset copy** — Pushes `raw_dataset.zip` from `ai-master` to `z170n`.
4. **Repo clone** — Git-clones `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + pip** — Installs ML stack (numpy, scipy, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime) into `.venv/`.
6. **Piper-train install** — `pip install --no-deps -e .` plus `build_monotonic_align.sh` to compile the Cython `core.so`.
7. **Base checkpoint** — Downloads `amy_medium.ckpt` from Hugging Face (URL base64-encoded in playbook vars).
8. **GPU coordination** — `run_training.sh` wrapper stops `llama-server` before training, restarts after.

### Deployment Flow — GPT-SoVITS (`orin-nano`)

1. **Stop inference** — `systemctl stop raphael-tts gpt-sovits-backend` to free unified memory.
2. **Copy script** — Deploys `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute training** — Runs the 5-stage pipeline via `venv/bin/python3` with `LD_LIBRARY_PATH` set for CUDA 12.6 (aarch64). Async with 1800s timeout, 15s poll interval.
4. **Restart inference** — `systemctl restart gpt-sovits-backend raphael-tts` with new weights.
5. **Health check** — Waits for port **9880** on `127.0.0.1` (GPT-SoVITS backend) with 120s timeout.

### Key Ports & Services

- **Port 9880** — GPT-SoVITS backend inference API on `orin-nano`
- **Systemd units** — `raphael-tts`, `gpt-sovits-backend` (orin-nano), `llama-server` (z170

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:33 PM EST.*
