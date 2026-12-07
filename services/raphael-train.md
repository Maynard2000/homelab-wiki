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

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals, and produces strict transcript-aligned training lists. Output is printed as a summary via `debug` on `miner_out.stdout_lines`.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`:

1. **System deps** – installs audio codecs and build tools.
2. **Directory scaffold** – creates `/opt/raphael-train/`, `work/`, and `base_ckpt/`.
3. **Raw dataset** – copies `raw_dataset.zip` from the control node (`ai-master`) to `z170n`.
4. **Piper clone** – fetches `https://github.com/rhasspy/piper.git` at `master`.
5. **Virtualenv** – creates `.venv` and installs the ML/audio stack via `pip`.
6. **piper-train editable install** – installs from source with `--no-deps`, then compiles the `monotonic_align` Cython extension (guarded by `creates:` so it only runs once).
7. **Base checkpoint** – downloads `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace via a base64-encoded URL for transfer learning.
8. **Runner wrapper** – deploys `run_training.sh` that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano` in a coordinated sequence:

1. **Stop inference services** – `raphael-tts` and `gpt-sovits-backend` systemd units are stopped to free the Orin Nano's unified memory.
2. **Copy script** – `run_sage_finetune.py` is deployed to `/opt/raphael-tts-dataset/train_sage/`.
3. **Execute fine-tuning** – the script runs asynchronously (up to 1800 s, polled every 15 s) with a custom `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries for aarch64.
4. **Restart services** – `gpt-sovits-backend` and `raphael-tts` are restarted with the new weights.
5. **Health check** – waits for port `9880` on `127.0.0.1` (up to 120 s) to confirm the backend is serving.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy_raphael_train_z170n.yml` | `z170n` (default) | Full environment provisioning + checkpoint download |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining and transcript alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → train → restart → health check |

### `run_sage_finetune.py` – Five-Stage Pipeline

The Python script executes five sequential stages, all in FP32 precision:

| Stage | What Happens | Key Details |
|-------|--------------|-------------|
| **1/5** – Feature extraction | Extracts phonemes and BERT/HuBERT features from prepared WAV clips | Uses `chinese-roberta-wwm-ext-large` for BERT, `chinese-hubert-base` for HuBERT; writes to `EXP_DIR` |
| **2/5** – Dataset preparation | Prepares training lists and metadata for GPT-SoVITS | Sets `inp_text`, `inp_wav_dir`, `exp_name=raphael_sage`, version `v2` |
| **3/5** – SoVITS vocoder training | Fine-tunes the SoVITS vocoder for 8 epochs | Skips if `raphael_sage_e8*.pth` already exists; uses `s2_train.py` with `s2.json` config |
| **4/5** – GPT semantic model training | Fine-tunes the GPT semantic model for 10 epochs, batch size 2 | Uses `s1longer-v2.yaml` config; saves every 5 epochs; outputs to `WEIGHTS_DIR` |
| **5/5** – Weight collection | Locates latest `.pth` (SoVITS) and `.ckpt` (GPT) weights | Raises `RuntimeError` if either is missing; prints paths for downstream use |

### Data Flow

```
Source Audio → [mine_and_align_sage.py] → /opt/raphael-tts-dataset/isolated/
                                                    ↓
                              ffmpeg (highpass 80Hz, 32kHz, mono, PCM s16le)
                                                    ↓
                              /opt/raphael-tts-dataset/train_sage/wavs/sage_*.wav
                                                    ↓
                              train.list (pipe-delimited: path|exp_name|lang|text)
                                                    ↓
                    [run_sage_finetune.py] → /opt/gpt-sovits/custom_weights/
                                                    ↓
                              gpt-sovits-backend (port 9880) serves new model
```

### GPU Memory Coordination

- **z170n**: `run_training.sh` detects whether `llama-server` is running, pauses it during Piper training, then resumes it—preventing VRAM contention on the 1080 Ti.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training, then restarts them afterward. This is critical because the Orin Nano uses unified memory shared between CPU and GPU.

### Port and Service Map

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | Inference server for GPT-SoVITS TTS |
| `raphael-tts` | orin-nano | — | TTS orchestration layer (depends on backend) |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Idempotency and Safety Guards

- `creates:` arguments on pip install and checkpoint download prevent redundant work on re-runs.
- SoVITS training skips if `raphael_sage_e8*.pth` already exists in `WEIGHTS_DIR`.
- The `async: 1800` / `poll: 15` pattern on the fine-tuning task allows long-running training without blocking the Ansible control node indefinitely.
- The `wait_for` task on port 9880 with a 120-second timeout ensures the backend is healthy before declaring success.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:43 PM EST.*
