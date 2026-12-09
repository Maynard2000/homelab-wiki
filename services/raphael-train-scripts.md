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

1. **Dataset prep** — ffmpeg trims each isolated vocal WAV (highpass 80 Hz, resample to 32 kHz mono PCM), writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS's `s2_preprocess` using Chinese-RoBERTa-wwm-ext-large and HuBERT-base pretrained models.
3. **SoVITS (s2) training** — FP32 fine-tune of the semantic-to-mel decoder using pretrained `s2G2333k.pth` / `s2D2333k.pth`.
4. **GPT (s1) training** — fine-tunes the BERT-based text-to-semantic model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — copies final `.pth` / `.ckpt` into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` automates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (30-minute timeout), then **restarts** both services and waits for port **9880** to reopen.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A self-contained loop that:

- **Synthesizes** three benchmark prompts via the GPT-SoVITS backend on `127.0.0.1:9880`.
- **Scores** each candidate WAV against a reference clip using **MFCC cosine similarity** (20-dim MFCC, mean + std, L2-normalized).
- **Logs** results to `history.jsonl` and `state.json` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Triggers re-training** if quality drops below threshold, backing up previous weights to `backup_prev/`.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`. The playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repo, creates a venv with the full ML stack (PyTorch, librosa, demucs, speechbrain, faster-whisper), builds the `monotonic_align` Cython extension, and downloads the `amy_medium` base checkpoint for transfer learning. The `run_training.sh` wrapper **pauses llama-server** during training to reclaim GPU VRAM on the GTX 1080 Ti, then resumes it afterward.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on Alpine Linux with OpenRC. Runs `raphael_speak.py` — a native ONNX Runtime + espeak-ng wrapper serving `en_US-amy-medium.onnx` on **port 8880**. A reference clip (`raphael_ref_predator.wav`) is preprocessed with ffmpeg (highpass, silence removal, resample to 22050 Hz mono) for voice cloning.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`. Provides a lazy-loaded Kokoro engine singleton that reads model and voice files from `/opt/raphael-tts/`, serving as an alternative synthesis backend.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS fine-tune)
├── deploy_raphael_train_z170n.yml → z170n (Piper training env)
├── deploy_raphael_tts_alpine.yml  → pi4-worker-01 (ONNX inference)
└── deploy-orin-kokoro.yml     → orin-nano (Kokoro engine)
```

### Key Ports & Services

| Service | Host | Port |
|---|---|---|
| GPT-SoVITS backend | `orin-nano` | 9880 |
| TTS synthesis (ONNX) | `pi4-worker-01` (`192.168.1.196`) | 8880 |

### Data Flow

1. **Raw voice clips** are isolated (vocal-separated) into `/opt/raphael-tts-dataset/isolated/` on the Orin Nano.
2. `run_sage_finetune.py` preprocesses → trains → exports weights to `/opt/gpt-sovits/custom_weights/`.
3. `gpt-sovits-backend` loads the latest weights and serves synthesis on port 9880.
4. `nightly_tts_trainer.py` hits port 9880, evaluates quality, and triggers re-training if needed.
5. On z170n, the Piper pipeline uses the same raw dataset (zipped from ai-master) for transfer-learning from `amy_medium.ckpt`.
6. The pi4-worker-01 runs lightweight ONNX inference independently for low-latency speech output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:44 PM EST.*
