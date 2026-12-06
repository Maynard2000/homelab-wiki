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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals via UVR (producing files like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav` in the `isolated/` directory), and aligns transcripts to clips. Output is a mining summary printed to stdout.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio codecs and build tools.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to z170n.
4. **Piper clone** – fetches `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + ML stack** – installs all Python dependencies into `.venv/`.
6. **Editable install + Cython build** – installs `piper-train` with `--no-deps`, then compiles the `monotonic_align` C extension (guarded by a `creates:` check for `core.so`).
7. **Base checkpoint download** – decodes a base64-encoded HuggingFace URL and downloads `amy_medium.ckpt` (epoch 1999, step 164000) for transfer learning.
8. **Training wrapper** – deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** – halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory.
2. **Deploy script** – copies `run_sage_finetune.py` into the training directory.
3. **Execute fine-tuning** – runs the Python script with extended `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64. The script executes five stages:
   - **[1/5] Phoneme & BERT feature extraction** – prepares text/wav inputs using pretrained BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) models.
   - **[2/5] Dataset preparation** – processes clips through GPT-SoVITS data pipeline.
   - **[3/5] SoVITS vocoder training** – 8 epochs, FP32 precision, using pretrained `s2G2333k.pth` as starting point.
   - **[4/5] SoVITS weight check** – skips if `raphael_sage_e8*.pth` already exists.
   - **[5/5] GPT semantic model training** – 10 epochs, FP32, batch size 2, using pretrained `s1bert25hz-5kh-longer` checkpoint. Saves weights to `/opt/gpt-sovits/custom_weights/`.
4. **Restart inference** – restarts `gpt-sovits-backend` and `raphael-tts` with new weights.
5. **Health check** – waits up to 120s for port `9880` on `127.0.0.1` to confirm the backend is serving.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Trigger |
|----------|--------|---------|
| `deploy_raphael_train_z170n.yml` | `z170n` (or `target_worker` var) | Manual or scheduled |
| `mine-sage-dataset.yml` | `orin-nano` | Before fine-tuning |
| `finetune-gpt-sovits.yml` | `orin-nano` | After dataset mining |

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                          run_sage_finetune.py (ffmpeg highpass 80Hz, 32kHz mono)
                                              ↓
                          /opt/raphael-tts-dataset/train_sage/wavs/sage_*.wav
                                              ↓
                          GPT-SoVITS s2_train.py → custom_weights/raphael_sage_e*.pth
                          GPT-SoVITS s1_train.py → custom_weights/raphael_sage-e*.ckpt
                                              ↓
                          gpt-sovits-backend (port 9880) loads new weights
```

### GPU Memory Coordination

- **z170n**: `run_training.sh` detects if `llama-server` is running, pauses it during Piper training, then resumes it—preventing VRAM OOM on the 11 GB GTX 1080 Ti.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd services before training, then restarts them after. This is critical because the Orin Nano shares memory between CPU and GPU.

### Training Clips

The `run_sage_finetune.py` script hardcodes eight specific clips (IDs `0008` through `0161`) with their transcript text. Each clip is sourced from the UVR-isolated vocals directory, resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter, and written into a `train.list` file in GPT-SoVITS format (`path|speaker|language|text`).

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference serving fine-tuned weights |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- Piper Cython build uses `creates:` to skip if `core.so` exists.
- Checkpoint download uses `creates:` to skip if `amy_medium.ckpt` exists.
- SoVITS stage-4 checks for existing `raphael_sage_e8*.pth` before retraining.
- The fine-tuning task runs `async: 1800` with `poll: 15` to handle long-running GPU work without blocking Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:33 UTC.*
