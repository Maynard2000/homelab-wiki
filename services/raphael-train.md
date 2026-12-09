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

- **System dependencies** — `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, `curl`, `zip`/`unzip` are installed via `apt` to support audio I/O, phonemization, and native extension compilation.
- **Python virtualenv** (`/opt/raphael-train/.venv/`) — isolates the ML stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper repo** — cloned from `github.com/rhasspy/piper` at `master`. The `piper-train` package is installed `--no-deps` and the `monotonic_align` Cython extension is compiled via `build_monotonic_align.sh`.
- **Base checkpoint** — `amy_medium.ckpt` (en_US-amy, epoch 1999, step 164000) is downloaded from HuggingFace as the starting point for transfer learning.
- **`run_training.sh`** — a wrapper script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

- **Dataset mining** (`mine-sage-dataset.yml`) — copies `mine_and_align_sage.py` to `orin-nano` and runs it inside `/opt/raphael-tts-dataset/venv/`. This script extracts and aligns vocal clips from source audio into the `isolated/` directory.
- **`run_sage_finetune.py`** — the core fine-tuning driver. It:
  1. Takes 8 Great Sage character clips (IDs `0008`–`0161`), applies `ffmpeg` highpass filtering at 80 Hz, resamples to 32 kHz mono PCM, and writes them to `train_sage/wavs/`.
  2. Generates a `train.list` manifest mapping each WAV to its transcript text.
  3. Runs a 5-step pipeline: phoneme/BERT feature extraction → SoVITS (s2) fine-tuning → GPT (s1) fine-tuning → weight export.
  4. Uses pretrained models: `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer` checkpoint, `chinese-roberta-wwm-ext-large` BERT, and `chinese-hubert-base` HuBERT.
  5. Outputs final weights to `/opt/gpt-sovits/custom_weights/`.

### Inference Services (affected by training)

- **`raphael-tts`** — systemd service serving the TTS voice model.
- **`gpt-sovits-backend`** — systemd service exposing the GPT-SoVITS inference API on **port 9880** (localhost).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 fine-tuning |

### Deployment Flow

**`z170n` (Piper):**
1. `apt` installs system dependencies.
2. Directory structure created under `/opt/raphael-train/` (owned by `maynard`).
3. `raw_dataset.zip` copied from `ai-master` control node.
4. Piper repo cloned; `piper-train` installed editable; Cython extension built.
5. Base checkpoint downloaded via base64-encoded HuggingFace URL.
6. `run_training.sh` deployed — wraps training with `llama-server` pause/resume logic.

**`orin-nano` (GPT-SoVITS):**
1. `mine-sage-dataset.yml` runs dataset mining script to produce isolated vocal stems.
2. `finetune-gpt-sovits.yml` executes the full fine-tune cycle:
   - **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory.
   - Copies `run_sage_finetune.py` to `train_sage/`.
   - Runs the script with extended `LD_LIBRARY_PATH` for CUDA 12.6 (aarch64) and NVIDIA cuDSS/cusparselt libs.
   - Executes asynchronously (1800s timeout, 15s poll interval).
   - **Restarts** both inference services with fine-tuned weights.
   - Waits for port **9880** on `127.0.0.1` to confirm backend readiness (120s timeout).

### Data Flow Summary

```
Source audio → mine_and_align_sage.py → isolated/ (UVR stems)
    → run_sage_finetune.py → train_sage/wavs/ (filtered 32kHz)
    → train

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:49 AM EST.*
