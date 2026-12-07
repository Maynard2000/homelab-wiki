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

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` playbook) extracts isolated vocal stems from source audio using UVR-MDX-NET-Inst_HQ_3 separation, then aligns transcripts to clips. It runs inside the dataset venv (`/opt/raphael-tts-dataset/venv`) and outputs cleaned wav files into `/opt/raphael-tts-dataset/isolated/`.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the core training orchestrator. It performs a full retrain cycle:

1. **Prepares training wavs** — trims silence, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM via ffmpeg.
2. **Configures S1 training** — reads `s1longer-v2.yaml`, sets epochs, batch size 2, precision `32-true`, and points to pretrained S1 weights.
3. **Configures S2 training** — reads `s2.json`, sets version `v2`, batch size 2, disables fp16, configures pretrained S2G/S2D discriminators.
4. **Runs training** — executes GPT-SoVITS training scripts via subprocess.
5. **Updates inference config** — writes `tts_infer.yaml` pointing to the latest S1 `.ckpt` and S2 `.pth` checkpoints.
6. **Restarts services** — starts `gpt-sovits-backend` after training completes.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py`. It wraps the training loop with an evaluation gate: it synthesizes benchmark prompts, compares output quality (using MFCC profile similarity against reference clips), and only promotes new weights if quality meets or exceeds the current model. State is tracked in `state.json` and `history.jsonl`.

### Evaluation System

The evaluator uses three fixed benchmark prompts (Great Sage–style lines about power distribution, storage integrity, and thermal limits). For each prompt, it:

1. Calls the inference backend at `127.0.0.1:9880` with the text, a reference audio clip, and sampling parameters (`top_k=5`, `top_p=0.85`, `temperature=0.6`).
2. Extracts a 20-coefficient MFCC profile (mean + std, L2-normalized) from both the reference and generated wav.
3. Compares cosine similarity to determine if the new model output is acceptable.

### Verified Clips

Training uses 8 specific clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known Great Sage dialogue transcripts. These are the ground-truth voice samples.

### Piper Training Pipeline (z170n)

An alternative path deployed via `deploy_raphael_train_z170n.yml`. It clones the Piper repo, installs a full ML stack (pytorch-lightning, speechbrain, faster-whisper, demucs, librosa), downloads a base `en_US-amy-medium` checkpoint for transfer learning, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and runs `mine_and_align_sage.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper environment setup with dependencies |

### Service Coordination & Memory Management

The Jetson Orin Nano uses unified memory shared between CPU and GPU. The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd units before training begins, freeing RAM for the training process. After training, the nightly trainer restarts `gpt-sovits-backend` and waits 15 seconds before serving.

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                    ffmpeg trim/resample → /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    S1 training (BERT semantic) → logs_s1/ → .ckpt weights
                                              ↓
                    S2 training (VITS generative) → logs_s2/ → .pth weights
                                              ↓
                    /opt/gpt-sovits/custom_weights/ (deployed)
                                              ↓
                    gpt-sovits-backend (port 9880) → inference
                                              ↓
                    nightly_eval/ → benchmark wavs + MFCC scoring → promote or rollback
```

### Key Ports & Endpoints

- **Port 9880** — GPT-SoVITS inference backend on orin-nano (localhost only). The evaluator and any TTS consumers hit this endpoint with JSON payloads containing text, reference audio path, and sampling parameters.

### Checkpoint Management

Weights are stored in `/opt/gpt-sovits/custom_weights/`. The trainer globs for `{EXP_NAME}_e*.pth` (S2) and `{EXP_NAME}-e*.ckpt` (S1), sorted by modification time to find the latest. A `backup_prev/` subdirectory holds the previous generation for rollback. The experiment name is `raphael_sage`.

### Python Environment Separation

Two venvs are maintained: `/opt/gpt-sovits/venv` for the GPT-SoVITS engine (training + inference), and `/opt/raphael-tts-dataset/venv` for dataset mining (librosa, UVR tools). This prevents dependency conflicts between the audio processing pipeline and the ML training stack.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:33 AM EST.*
