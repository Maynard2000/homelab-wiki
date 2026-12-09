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
| TTS synthesis worker | `pi4-worker-01` (`192.168.1.196`) | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | Kokoro model engine at `/opt/raphael-tts/` |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — ffmpeg trims isolated vocal WAVs (highpass 80 Hz, resample to 32 kHz mono PCM), writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS's `s2_pretrain` stage using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **SoVITS (s2) training** — fine-tunes the speaker encoder and text-to-mel model in FP32 (no half-precision on ARM).
4. **GPT (s1) training** — fine-tunes the BERT-based duration/pitch predictor.
5. **Weight export** — copies final `.pth`/`.ckpt` files into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` **stops** `raphael-tts` and `gpt-sovits-backend` systemd services before training (to free Orin's unified memory), runs the script asynchronously (30-min timeout), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A self-contained loop that:

- **Synthesizes** three benchmark prompts via the GPT-SoVITS backend on `127.0.0.1:9880`.
- **Scores** each output by extracting a 40-dim MFCC profile (mean + std of 20 coefficients) and computing cosine similarity against a verified reference clip.
- **Logs** results to `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up** current weights to `backup_prev/` and triggers re-training if quality drops below threshold.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`. The playbook:

- Installs system deps (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones `rhasspy/piper` and installs `piper-train` with a Cython `monotonic_align` extension.
- Downloads the `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- Deploys `run_training.sh`, which **pauses llama-server** during training to reclaim GPU memory, then resumes it afterward.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on Alpine Linux with OpenRC. Runs `raphael_speak.py`, a native ONNX Runtime wrapper using `en_US-amy-medium.onnx` + espeak-ng phonemization, serving on **port 8880**.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`. Provides a Kokoro model engine with lazy-loaded singleton pattern (`get_engine()`), serving as an alternative synthesis backend.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS training)
├── deploy_raphael_train_z170n.yml → z170n (Piper training)
├── deploy_raphael_tts_alpine.yml  → pi4-worker-01 (ONNX inference)
└── deploy-orin-kokoro.yml     → orin-nano (Kokoro engine)
```

### Key Ports & Services

| Service | Host | Port |
|---|---|---|
| GPT-SoVITS backend | `orin-nano` | 9880 |
| Raphael TTS (ONNX) | `pi4-worker-01` (`192.168.1.196`) | 8880 |

### Data Flow

1. **Source clips** live in `/opt/raphael-tts-dataset/isolated/` on `orin-nano`, extracted via UVR-MDX-NET.
2. **Training** produces weights in `/opt/gpt-sovits/custom_weights/`.
3. **Nightly eval** hits the backend at `127.0.0.1:9880`, scores outputs, and conditionally re-triggers training.
4. **Inference** is served by `raphael-tts` (GPT-SoVITS) on Orin or the ONNX worker on `pi4-worker-01`, consumed by the Great Sage HUD on `ai-master`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:38 AM EST.*
