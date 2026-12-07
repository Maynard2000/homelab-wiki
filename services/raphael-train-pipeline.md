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

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` playbook) extracts isolated vocal stems from source audio using UVR-MDX-NET-Inst_HQ_3 separation, then performs strict transcript alignment to ensure only accurately transcribed clips enter the training set. Output lands in `/opt/raphael-tts-dataset/isolated/` as files like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### Autonomous Voice Optimizer

The `autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) orchestrates the nightly improvement loop:

1. **Evaluate** — Synthesizes three benchmark prompts via the running inference backend on port `9880`, then computes MFCC similarity scores against reference clips using `librosa`.
2. **Decide** — Compares current quality against `state.json` and appends results to `history.jsonl`.
3. **Retrain** — If quality meets criteria, incrementally trains additional epochs on verified clips, updating S1 and S2 weights.
4. **Deploy** — Writes new inference config and restarts `gpt-sovits-backend` to serve the updated model.

### Verified Clips

Eight clips are used as ground-truth training data, identified by ID (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`), each with an exact transcript. These are Great Sage dialogue lines processed through vocal isolation.

### Piper Pipeline (z170n — Alternative)

A secondary pipeline on z170n uses the **Piper** TTS engine with transfer learning from the `en_US-amy-medium` base checkpoint. It installs `piper-train` with the full ML stack (PyTorch Lightning, Demucs, SpeechBrain, faster-whisper) and includes a wrapper script (`run_training.sh`) that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares training directory, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, removes deprecated trainer |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes dataset mining/alignment script |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, venv, checkpoint, runner) |

### Training Flow (orin-nano)

```
Isolated wavs → ffmpeg trim (highpass 80Hz, 32kHz mono PCM)
              → train.list manifest
              → [1/5] Phoneme & BERT feature extraction
              → [2/5] HuBERT feature extraction
              → [3/5] S1 training (semantic model, batch_size=2, 32-bit precision)
              → [4/5] S2 training (VITS waveform gen, batch_size=2, fp16 disabled)
              → [5/5] Write inference config → restart gpt-sovits-backend
```

### Key Configuration Details

- **S1 training config** (`s1_raphael.yaml`): Derived from `s1longer-v2.yaml`, pretrained from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, saves to `/opt/gpt-sovits/custom_weights`.
- **S2 training config** (`s2_raphael.json`): Derived from `configs/s2.json`, pretrained from `s2G2333k.pth` / `s2D2333k.pth`, saves every epoch.
- **Inference config** (`tts_infer.yaml`): Points to latest S1 `.ckpt` and S2 `.pth` by modification time, device `cuda`, half-precision disabled.

### Service Coordination

The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` before training to free the Jetson Orin Nano's unified memory. After training completes, the trainer script restarts `gpt-sovits-backend` and waits 15 seconds before serving requests on port **9880**.

### Data Flow Summary

```
Source audio → UVR vocal isolation → /opt/raphael-tts-dataset/isolated/
    → ffmpeg preprocessing → /opt/raphael-tts-dataset/train_sage/wavs/
    → GPT-SoVITS S1+S2 training → /opt/gpt-sovits/custom_weights/
    → Inference backend (port 9880) → Benchmark eval → nightly_eval/
    → Quality gate → Incremental retrain (loop)
```

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:47 AM EST.*
