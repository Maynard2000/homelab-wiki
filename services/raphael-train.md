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

The Piper track fine-tunes a neural TTS voice using the **Piper** framework (rhasspy/piper). It starts from a pre-trained `en_US-amy-medium` checkpoint downloaded from HuggingFace and performs transfer learning on a custom dataset. The pipeline installs a full ML/audio stack—PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, onnxruntime—inside an isolated virtualenv. A Cython extension (`monotonic_align`) is compiled for the VITS alignment loss. A wrapper script (`run_training.sh`) intelligently pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a custom voice model using the **GPT-SoVITS v2** architecture. The `run_sage_finetune.py` script executes a five-stage pipeline:

1. **Audio preparation** – UVR-isolated vocal stems are high-pass filtered, resampled to 32 kHz mono PCM, and written into a training list.
2. **Phoneme & BERT feature extraction** – Uses Chinese RoBERTa and HuBERT pretrained models to extract linguistic features.
3. **SoVITS (s2) fine-tuning** – Trains the VITS-based acoustic model from pretrained `s2G2333k` / `s2D2333k` checkpoints in FP32.
4. **GPT (s1) fine-tuning** – Trains the autoregressive text-to-token model from `s1bert25hz` checkpoint.
5. **Weight export** – Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, which autonomously mines and aligns transcript-verified audio clips from source material into the isolated vocal stems directory.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Deployment Flow – Piper (`z170n`)

- **System deps**: `apt` installs ffmpeg, espeak-ng, libsndfile, python3-venv, build-essential, git, curl.
- **Directory structure**: Creates `/opt/raphael-train/`, `work/`, `base_ckpt/` owned by user `maynard`.
- **Dataset**: Copies `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`).
- **Repo clone**: Clones `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
- **Virtualenv**: Installs ML stack (numpy, scipy, torch, librosa, demucs, faster-whisper, etc.) into `.venv/`.
- **Cython build**: Runs `build_monotonic_align.sh` to compile the alignment kernel (`core.so`).
- **Checkpoint**: Downloads `amy_medium.ckpt` (base64-encoded HuggingFace URL) into `base_ckpt/`.
- **GPU coordination**: `run_training.sh` detects if `llama-server` is running, stops it, trains, then restarts it.

### Deployment Flow – GPT-SoVITS (`orin-nano`)

- **Service stop**: Stops `raphael-tts` and `gpt-sovits-backend` systemd units to free unified memory.
- **Script copy**: Deploys `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
- **Execution**: Runs the fine-tuning script with extended `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64. Async with 1800s timeout, polling every 15s.
- **Service restart**: Restarts `gpt-sovits-backend` and `raphael-tts` with new weights.
- **Health check**: Waits for port **9880** on `127.0.0.1` (GPT-SoVITS backend) to confirm readiness (120s timeout).

### Data Flow Summary

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                        run_sage_finetune.py (ffmpeg prep + 5-stage train)
                                              ↓
                        /opt/gpt-sovits/custom_weights/ → gpt-sovits-backend (:9880)
```

```
raw_dataset.zip → /opt/raphael-train/work/ → Piper transfer learning
                                              ↓
                        amy_medium.ckpt base → fine-tuned Piper voice model
```

### Key Ports & Services

- **9880** – GPT-SoVITS backend inference endpoint on `orin-nano`
- **systemd units**: `raphael-tts`, `gpt-sovits-backend` (orin-nano); `llama-server` (z170n

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:55 AM EST.*
