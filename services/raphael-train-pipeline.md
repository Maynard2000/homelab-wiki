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

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` playbook) extracts isolated vocal clips from source audio, aligns transcripts to clips, and populates the `/opt/raphael-tts-dataset/isolated/` directory with clean, labeled training material. It runs in its own virtualenv (`/opt/raphael-tts-dataset/venv`) to avoid dependency conflicts with the training stack.

### Nightly Voice Optimizer

The `autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) orchestrates the nightly improvement loop:

1. **Evaluate** — Synthesize benchmark prompts using the current model, compute MFCC similarity against reference clips.
2. **Decide** — Compare quality scores against `state.json` history; if improved or stale, trigger retraining.
3. **Retrain** — Run S1 and S2 fine-tuning epochs on verified clips, save new checkpoints.
4. **Deploy** — Update inference config, restart `gpt-sovits-backend`, log results to `history.jsonl`.

### Piper Pipeline (z170n)

An alternative training path using the Piper TTS engine on the GTX 1080 Ti. It performs transfer learning from a base `en_US-amy-medium` checkpoint, using the same isolated vocal dataset. The `run_training.sh` wrapper pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares training dirs, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, removes deprecated trainer |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes dataset miner/aligner |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, venv, checkpoint, runner) |

### Training Data Flow (orin-nano)

```
isolated/raphael_XXXX_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav
        │
        ▼  ffmpeg: highpass=80, 32kHz, mono, pcm_s16le
train_sage/wavs/sage_XXXX.wav
        │
        ▼  train.list (path|exp_name|lang|text)
        │
        ├──► [1/5] Phoneme & BERT feature extraction (S1 prep)
        ├──► [2/5] HuBERT feature extraction (S2 prep)
        ├──► [3/5] S1 training (s1_raphael.yaml config)
        ├──► [4/5] S2 training (s2_raphael.json config)
        └──► [5/5] Weight export → /opt/gpt-sovits/custom_weights/
```

### Training Configuration Details

**S1 config** (`s1_raphael.yaml`): epochs, batch_size=2, precision=32-true, saves latest weights to `WEIGHTS_DIR`, uses pretrained `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.

**S2 config** (`s2_raphael.json`): epochs, batch_size=2, fp16_run=False, saves every epoch, uses pretrained `s2G2333k.pth` / `s2D2333k.pth`, GPU 0 only.

### Inference Integration

After training, the optimizer writes `configs/tts_infer.yaml` pointing to the latest S1/S2 weights:

```yaml
custom:
  bert_base_path: GPT_SoVITS/pretrained_models/chinese-roberta-wwm-ext-large
  cnhuhbert_base_path: GPT_SoVITS/pretrained_models/chinese-hubert-base
  device: cuda
  is_half: False
  t2s_weights_path: <latest_s1.ckpt>
  version: v2
  vits_weights_path: <latest_s2.pth>
```

The `gpt-sovits-backend` systemd service reads this config and serves inference on **port 9880** (HTTP). The evaluation loop hits `http://127.0.0.1:9880` with benchmark prompts to score output quality.

### Memory Management

The Orin Nano has unified memory shared between CPU and GPU. The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` before training begins, then the optimizer restarts `gpt-sovits-backend` after training completes (with a 15-second sleep for model loading).

### Verified Clips

Eight clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) serve as the ground-truth training set. Three benchmark prompts are used for nightly quality evaluation but are never trained on, preventing overfitting.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:05 AM EST.*
