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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `debug` after completion.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio/build libraries via `apt`.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Dataset transfer** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** – fetches `rhasspy/piper` at `master` into `/opt/raphael-train/piper/`.
5. **Virtualenv + ML stack** – creates `.venv` and installs all Python dependencies.
6. **Editable install + Cython build** – installs `piper-train` with `--no-deps`, then compiles the `monotonic_align` C extension (guarded by a `creates:` check on `core.so`).
7. **Base checkpoint download** – retrieves `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL, stored in `base_ckpt/`.
8. **Training wrapper** – deploys `run_training.sh`, a script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** – halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory.
2. **Deploy script** – copies `run_sage_finetune.py` to the training directory.
3. **Execute fine-tuning** – runs the script with `LD_LIBRARY_PATH` set for CUDA 12.6 on aarch64. The script executes five stages:
   - **[1/5] Phoneme & BERT feature extraction** – prepares text/wav inputs using pretrained BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) models.
   - **[2/5] Dataset preparation** – processes clips through GPT-SoVITS pipeline.
   - **[3/5] SoVITS vocoder training** – 8 epochs, FP32, using pretrained `s2G2333k.pth` as starting point.
   - **[4/5] SoVITS weight output** – skips if `raphael_sage_e8*.pth` already exists.
   - **[5/5] GPT semantic model training** – 10 epochs, batch size 2, FP32 precision, using pretrained `s1bert25hz-5kh-longer` checkpoint. Saves weights to `/opt/gpt-sovits/custom_weights/`.
4. **Restart services** – brings `gpt-sovits-backend` and `raphael-tts` back up with new weights.
5. **Health check** – waits for port `9880` on `127.0.0.1` (up to 120 s) to confirm the backend is serving.

### Audio Preprocessing in `run_sage_finetune.py`

Each of the eight Great Sage clips is processed through `ffmpeg`: highpass filter at 80 Hz, resampled to 32 kHz mono, encoded as PCM 16-bit LE. Source files are UVR-isolated vocals (`raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`) from the `isolated/` directory. Output clips are written to `train_sage/wavs/` and registered in `train.list` with speaker tag `en` and transcript text.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Trigger |
|----------|--------|---------|
| `deploy_raphael_train_z170n.yml` | `z170n` (default via `target_worker` var) | Manual or scheduled |
| `mine-sage-dataset.yml` | `orin-nano` | Before fine-tuning |
| `finetune-gpt-sovits.yml` | `orin-nano` | After dataset mining |

### GPU Memory Coordination

Both nodes employ service-parking strategies to prevent OOM during training:

- **z170n**: `run_training.sh` detects and pauses `llama-server` before Piper training begins, then restores it.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` via `systemd` module, runs training asynchronously (1800 s timeout, 15 s poll), then restarts both services.

### Data Flow

```
Source audio → mine_and_align_sage.py (orin-nano)
    → /opt/raphael-tts-dataset/isolated/ (UVR vocal stems)
    → run_sage_finetune.py preprocesses via ffmpeg
    → /opt/raphael-tts-dataset/train_sage/wavs/ + train.list
    → GPT-SoVITS 5-stage pipeline
    → /opt/gpt-sovits/custom_weights/ (raphael_sage_e*.pth, raphael_sage-e*.ckpt)
    → gpt-sovits-backend restarts, serving on port 9880
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency Guards

- `piper-train` install guarded by `creates: core.so`.
- Checkpoint download guarded by `creates: amy_medium.ckpt`.
- SoVITS stage-4 training skipped if `raphael_sage_e8*.pth` already exists in `WEIGHTS_DIR`.
- All directory creation uses `state: directory` (idempotent).

### Execution Context

All training scripts run as user `maynard` (non-root) on both nodes. The `finetune-gpt-sovits.yml` playbook uses `become: false` for the training shell task, ensuring file ownership stays correct. The `LD_LIBRARY_PATH` is explicitly set to include CUDA 12.6 aarch64 paths and NVIDIA cuDSS/cusparselt libraries from the virtualenv's site-packages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:30 UTC.*
