# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline fine-tunes TTS models to produce the **Great Sage** voice persona across two hardware targets: an **NVIDIA Orin Nano** (ARM, unified memory) running **GPT-SoVITS v2**, and a **z170n workstation** (GTX 1080 Ti) running **Piper**. Both are orchestrated via Ansible playbooks from `homelab-iac`, with Python scripts handling dataset preparation, training, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Purpose |
|---|---|---|
| GPT-SoVITS v2 repo | `orin-nano` | Upstream model code at `/opt/gpt-sovits/repo` |
| GPT-SoVITS venv | `orin-nano` | Python 3.10 + CUDA 12.6 at `/opt/gpt-sovits/venv` |
| Fine-tune script | `orin-nano` | 5-step pipeline at `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights | `orin-nano` | `.pth` / `.ckpt` in `/opt/gpt-sovits/custom_weights/` |
| Nightly trainer | `orin-nano` | Re-eval & re-train loop (`nightly_tts_trainer.py`) |
| Nightly eval state | `orin-nano` | Quality history in `/opt/raphael-tts-dataset/nightly_eval/` |
| Piper repo | `z170n` | Piper TTS framework at `/opt/raphael-train/piper` |
| Piper venv | `z170n` | PyTorch, librosa, demucs at `/opt/raphael-train/.venv` |
| Base checkpoint | `z170n` | Transfer-learning base `amy_medium.ckpt` |
| Training runner | `z170n` | Pauses llama-server during training (`run_training.sh`) |
| TTS synthesis worker | `worker-01` (`192.168.1.196`) | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | Kokoro model engine at `/opt/raphael-tts/` |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — Each source clip from `/opt/raphael-tts-dataset/isolated/` (vocal-isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz high-pass filter. A `train.list` manifest is written mapping each WAV to the experiment name, language, and ground-truth transcript.

2. **Phoneme & BERT feature extraction** — GPT-SoVITS's `f0_extract` and `cnhubert` modules extract pitch contours and HuBERT embeddings. A Chinese-RoBERTa tokenizer handles text phonemization. Outputs land in `logs/raphael_sage/`.

3. **SoVITS (s2) fine-tuning** — The s2G (generator) and s2D (discriminator) checkpoints are fine-tuned in FP32 mode (`is_half=False`) to conserve precision on the Orin's unified memory. Training uses the pretrained `s2G2333k.pth` / `s2D2333k.pth` as starting weights.

4. **GPT (s1) fine-tuning** — The s1 BERT-based text-to-semantic-token model (`s1bert25hz-5kh-longer`) is fine-tuned to learn the Great Sage's prosody and pacing patterns.

5. **Weight export** — Final `.pth` and `.ckpt` files are copied to `/opt/gpt-sovits/custom_weights/` for the inference backend to load.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A nightly loop on `orin-nano` that:

- **Synthesizes** three benchmark prompts via the GPT-SoVITS backend on `127.0.0.1:9880` (HTTP POST with `ref_audio_path`, `temperature=0.6`, `top_k=5`).
- **Scores** each candidate WAV against a reference clip using **MFCC profile cosine similarity** (20 coefficients, mean + std concatenated, L2-normalized).
- **Persists** results to `state.json` and appends to `history.jsonl` for trend tracking.
- **Triggers re-training** if quality drops below threshold, backing up previous weights to `backup_prev/`.

### Piper Training (z170n)

Deployed via `deploy_raphael_train_z170n.yml`:

- Installs system deps (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repo and builds the `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) as a transfer-learning base.
- `run_training.sh` wraps the training run: it **pauses `llama-server`** to free GPU VRAM, runs Piper training, then resumes inference.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Action |
|---|---|---|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → run pipeline → restart |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper env setup + training |

### Service Lifecycle (Orin Nano)

The `finetune-gpt-sovits.yml` playbook manages a **stop-train-restart** cycle:

1. **Stop** `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin's unified memory (no separate VRAM).
2. **Run** `run_sage_finetune.py` asynchronously (up to 1800s, polled every 15s) with `LD_LIBRARY_PATH` set for CUDA 12.6 aarch64 libs.
3. **Restart** both services, then **wait** for port `9880` to open (120s timeout).

### Data Flow

```
Isolated clips (UVR) → ffmpeg resample → train.list
    → BERT/HuBERT features → s2 fine-tune → s1 fine-tune
    → custom_weights/ → gpt-sovits-backend (:9880)
    → nightly_tts_trainer.py evaluates → history.jsonl
```

### Key Ports

- **9880** — GPT-SoVITS inference API on `orin-nano` (localhost only)
- **8880** — ONNX TTS synthesis on `worker-01` (`192.168.1.196`)

### Recent Changes

- **Harness refactor** (`3b90bcc`): The training harness now uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for safer orchestration.
- **RAG sync** (`aafa184`, `dfe0085`): `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the voice pipeline's knowledge base current.
- **Tool safety** (`f29edaa`): The `TOOL SAFETY INVARIANT` prompt is synced with `harness_policy.MUTATING_TOOLS` to prevent accidental destructive operations during automated training runs.

---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:48 PM EST.*
