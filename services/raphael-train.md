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

Piper is a fast, local neural TTS engine. The training pipeline here performs **transfer learning**: it takes a pre-trained base checkpoint (`amy_medium.ckpt`, an English-US female voice at epoch 1999 / step 164000) and fine-tunes it on a custom voice dataset. The pipeline installs a full ML/audio stack—`numpy`, `scipy`, `librosa`, `soundfile`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`—into an isolated virtualenv. It also builds the `monotonic_align` Cython extension, which is required by the VITS (Variational Inference with Text-to-Speech) architecture that Piper uses internally.

A background runner script (`run_training.sh`) is deployed that **pauses `llama-server`** during training to free GPU VRAM on the GTX 1080 Ti, then resumes it afterward. This prevents OOM (out-of-memory) crashes when both the LLM inference server and the training job compete for the same 11 GB of VRAM.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

GPT-SoVITS is a two-stage voice cloning and synthesis model. The fine-tuning pipeline on the Jetson Orin Nano works with a curated set of **Great Sage** voice clips—eight specific lines extracted from anime source material, isolated from background music using UVR (Universal Voice Remover) with the MDX-NET-Inst-HQ model. The `run_sage_finetune.py` script executes a five-step process:

- **Step 1:** Extract phonemes and BERT features using Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base pretrained models.
- **Step 2–3:** Prepare and fine-tune the SoVITS (Stage 2) model using pretrained `s2G2333k.pth` and `s2D2333k.pth` weights.
- **Step 4–5:** Fine-tune the GPT (Stage 1) model using `s1bert25hz-5kh-longer` checkpoint.

Audio preprocessing applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and encodes as 16-bit PCM via `ffmpeg`. The entire run uses FP32 precision (`is_half: False`) and targets CUDA device 0.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, an autonomous script that mines and strictly aligns Great Sage voice clips from source media. It uses a dedicated virtualenv at `/opt/raphael-tts-dataset/venv/` and outputs aligned, transcript-matched clips to the dataset root for downstream fine-tuning.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Deployment Flow – Piper (`z170n`)

1. **System deps:** `apt` installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, and others.
2. **Directory scaffold:** Creates `/opt/raphael-train/`, `work/`, and `base_ckpt/` owned by `maynard`.
3. **Dataset copy:** Pushes `raw_dataset.zip` from `ai-master` to `z170n`.
4. **Clone & install:** Clones `rhasspy/piper` (master), creates `.venv`, installs ML stack via `pip`, builds `monotonic_align` Cython extension.
5. **Base checkpoint:** Downloads `amy_medium.ckpt` from Hugging Face (URL base64-encoded in playbook vars).
6. **Runner script:** Deploys `run_training.sh` that stops `llama-server`, runs training, then restarts `llama-server`.

### Deployment Flow – GPT-SoVITS (`orin-nano`)

1. **Stop inference:** `systemctl stop raphael-tts gpt-sovits-backend` to free the Orin Nano's unified memory.
2. **Copy script:** Pushes `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. **Run training:** Executes the five-step fine-tuning pipeline asynchronously (30-minute timeout, 15-second poll interval) with explicit `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64.
4. **Restart inference:** Restarts `gpt-sovits-backend` and `raphael-tts` systemd units with fine-tuned weights.
5. **Health check:** Waits for port **9880** on `127.0.0.1` to open (120-second timeout), confirming the backend is serving.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS backend inference endpoint on `orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:17 AM EST.*
