# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. The pipeline runs primarily on **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| GPT-SoVITS v2 repo | orin-nano | `/opt/gpt-sovits/repo` | Core TTS model & inference engine |
| GPT-SoVITS venv | orin-nano | `/opt/gpt-sovits/venv` | Python virtualenv for training/inference |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights` | Trained model checkpoints (S1 & S2) |
| Raphael TTS dataset | orin-nano | `/opt/raphael-tts-dataset` | Isolated vocal clips, training wavs, eval artifacts |
| Dataset venv | orin-nano | `/opt/raphael-tts-dataset/venv` | Separate venv for dataset mining/alignment |
| Nightly eval dir | orin-nano | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark outputs, state tracking, history |
| Autonomous voice optimizer | orin-nano | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Nightly retrain orchestrator |
| Piper training pipeline | z170n | `/opt/raphael-train` | Alternative Piper-based voice training |
| Piper venv | z170n | `/opt/raphael-train/.venv` | ML/audio stack for Piper |
| systemd: `raphael-tts` | orin-nano | — | Raphael TTS inference service |
| systemd: `gpt-sovits-backend` | orin-nano | — | GPT-SoVITS inference backend |

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine)

GPT-SoVITS is a two-stage voice cloning architecture:

- **Stage 1 (S1):** A BERT-based semantic model that converts text into intermediate representations. Uses `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT audio features.
- **Stage 2 (S2):** A VITS-based generative model that synthesizes the final waveform from S1's output, conditioned on a reference audio clip.

The trained model produces speech in the cloned voice when given new text plus a reference audio sample.

### Dataset Mining & Alignment

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` Ansible playbook) extracts isolated vocal clips from source audio, aligns them against known transcripts, and populates the `/opt/raphael-tts-dataset/isolated` directory with clean, labeled training material. It runs inside the dataset-specific venv at `/opt/raphael-tts-dataset/venv`.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the core orchestration script. It performs a full retrain cycle:

1. **Prepares training wavs** — trims silence, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM using `ffmpeg`.
2. **Trains S1** — writes a modified `s1_raphael.yaml` config (batch size 2, fp32 precision, saves every epoch) and invokes the GPT-SoVITS training pipeline using pretrained weights from `gsv-v2final-pretrained`.
3. **Trains S2** — writes a modified `s2_raphael.json` config (batch size 2, no fp16, saves every epoch) and runs S2 training with pretrained `s2G2333k.pth` and `s2D2333k.pth` checkpoints.
4. **Evaluates** — generates speech from benchmark prompts via the inference backend on port **9880**, extracts MFCC profiles (20 coefficients, mean+std, L2-normalized) from both reference and candidate wavs using `librosa`, and compares them.
5. **Updates state** — writes results to `state.json` and appends to `history.jsonl` in the nightly eval directory.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by the `nightly-tts-train.yml` playbook, this replaces the deprecated `nightly_tts_trainer.py`. It orchestrates the full nightly cycle autonomously — evaluating current model quality, deciding whether to retrain, and managing the service lifecycle (stopping inference to free unified memory on the Orin Nano, restarting after training completes).

### Verified Clips

The pipeline trains on a fixed set of 8 verified Great Sage vocal clips (IDs: 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161), each with an exact transcript. These are sourced from `/opt/raphael-tts-dataset/isolated` as UVR-MDX-NET-Inst_HQ_3 vocal extractions.

### Benchmark Prompts

Three fixed evaluation sentences are used to test output quality each night:

1. *"Notice, power distribution across all cluster nodes is stable. No anomalies detected."*
2. *"Confirmed, analysis of the storage array is complete. Data integrity verified at one hundred percent."*
3. *"Answer, thermal limits on all worker nodes remain well below threshold."*

### Piper Training Pipeline (z170n)

An alternative path deployed via `deploy_raphael_train_z170n.yml`. It clones the `rhasspy/piper` repo, installs a full ML stack (PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, onnxruntime), downloads a base `en_US-amy-medium` checkpoint for transfer learning, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services, ensures training directory exists, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (apt deps, git clone, venv, base checkpoint, training wrapper) |

### Service Lifecycle & Memory Management

The Orin Nano uses unified memory shared between CPU and GPU. During training, both inference services must be stopped:

```
systemctl stop raphael-tts gpt-sovits-backend
```

After training completes, the nightly trainer restarts the backend and waits 15 seconds before serving inference requests.

### Inference Endpoint

The GPT-SoVITS backend listens on **port 9880** (HTTP). The evaluation step sends POST requests with JSON payloads containing:

- `text` — the prompt to synthesize
- `ref_audio_path` — reference wav for voice conditioning
- `prompt_text` — transcript of the reference clip
- `top_k: 5`, `top_p: 0.85`, `temperature: 0.6` — sampling parameters

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                    ffmpeg trim/resample → /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    S1 training (BERT semantic) → logs_s1/ → .ckpt weights
                    S2 training (VITS generative) → logs_s2/ → .pth weights
                                              ↓
                    /opt/gpt-sovits/custom_weights/ (raphael_sage-e*.ckpt, raphael_sage_e*.pth)
                                              ↓
                    tts_infer.yaml updated → gpt-sovits-backend restart → port 9880
                                              ↓
                    Nightly eval: benchmark prompts → candidate wavs → MFCC comparison
                                              ↓
                    state.json / history.jsonl (quality tracking)
```

### Key Paths Referenced at Runtime

- **Pretrained S1:** `GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
- **Pretrained S2G:** `GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/s2G2333k.pth`
- **Pretrained S2D:** `GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/s2D2333k.pth`
- **BERT model:** `GPT_SoVITS/pretrained_models/chinese-roberta-wwm-ext-large`
- **HuBERT model:** `GPT_SoVITS/pretrained_models/chinese-hubert-base`
- **Inference config:** `GPT_SoVITS/configs/tts_infer.yaml` (rewritten each cycle with latest weight paths)

All training runs on GPU device `0` with `CUDA_VISIBLE_DEVICES=0`, fp32 precision, and batch size 2 — tuned for the Orin Nano's constrained memory envelope.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:40 AM EST.*
