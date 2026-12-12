# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael TTS pipeline trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. It runs primarily on **orin-nano** using **GPT-SoVITS v2** as the core engine, with an optional **Piper-based** training path on **z170n** (GTX 1080 Ti). An autonomous nightly optimizer incrementally improves voice quality by evaluating output against benchmark prompts, comparing MFCC profiles, and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path |
|---------|-------------|------|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` |
| Weight backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/backup_prev` |
| Raphael TTS dataset | `orin-nano` | `/opt/raphael-tts-dataset` |
| Dataset venv | `orin-nano` | `/opt/raphael-tts-dataset/venv` |
| Isolated vocal clips | `orin-nano` | `/opt/raphael-tts-dataset/isolated` |
| Training wavs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` |
| Nightly eval dir | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` |
| Autonomous optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` |
| Nightly trainer script | `orin-nano` | `nightly_tts_trainer.py` |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` |
| Dataset miner & aligner | `orin-nano` | `/opt/raphael-tts-dataset/mine_and_align_sage.py` |
| Piper training pipeline | `z170n` | `/opt/raphael-train` |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` |
| Piper base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` |
| systemd: `raphael-tts` | `orin-nano` | Inference service (stopped during training) |
| systemd: `gpt-sovits-backend` | `orin-nano` | Backend API (stopped during training) |

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine — `orin-nano`)

GPT-SoVITS is a few-shot voice cloning and TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre, prosody, and accent. The homelab fine-tunes it on eight verified Great Sage vocal clips to produce a dedicated character voice.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

This script mines raw audio sources, isolates vocals using UVR-MDX-NET (via `demucs`), and performs strict transcript alignment so each clip is paired with its exact spoken text. Output lands in `/opt/raphael-tts-dataset/isolated/` as clean vocal WAVs named `raphael_<clipid>_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline that:

1. **Prepares WAVs** — highpass-filters, resamples to 32 kHz mono PCM, and writes a `train.list` manifest.
2. **Extracts phonemes & BERT features** — uses Chinese-RoBERTa-wwm-ext-large for text encoding and HuBERT for audio representation.
3. **Trains S1 (duration predictor)** — learns timing/alignment from the reference clips.
4. **Trains S2 (acoustic model)** — generates mel-spectrograms conditioned on phonemes and speaker embedding.
5. **Copies final weights** — moves the trained `.pth` checkpoints into `/opt/gpt-sovits/custom_weights/`.

All training runs on CUDA device 0 with `is_half=False` (full precision) to maximize quality on the Orin Nano's unified memory.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous optimizer that runs on a schedule. Its loop:

1. **Synthesizes benchmark prompts** — sends three fixed evaluation texts to the local GPT-SoVITS inference API at `127.0.0.1:9880`.
2. **Extracts MFCC profiles** — computes 20-coefficient MFCC mean+std vectors (normalized) for both the reference clip and each candidate output using `librosa`.
3. **Scores similarity** — compares candidate MFCC profiles against the reference via cosine distance.
4. **Decides to retrain** — if quality drops below threshold, it triggers a fine-tune pass on the verified clips.
5. **Backs up weights** — previous weights are saved to `backup_prev/` before overwriting.
6. **Logs history** — appends results to `history.jsonl` and updates `state.json` for idempotent restarts.

### Piper Training Pipeline (`z170n`)

An alternative TTS path using the Piper engine (VITS-based). Deployed via `deploy_raphael_train_z170n.yml`, it:

- Clones the `rhasspy/piper` repo.
- Installs a full ML/audio stack (PyTorch Lightning, speechbrain, faster-whisper, demucs, onnxruntime).
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning.
- Builds the `monotonic_align` Cython extension required by piper-train.
- Deploys a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU VRAM on the GTX 1080 Ti.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `mine-sage-dataset.yml` | `orin-nano` | Copy & run dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services, deploy & run fine-tune |
| `fix_jetson_units.yml` | `orin-nano` | Repair nightly training env |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |

### Data Flow

```
Raw Audio Sources
  → mine_and_align_sage.py (isolate vocals, align transcripts)
    → /opt/raphael-tts-dataset/isolated/*.wav
      → run_sage_finetune.py (prepare, train S1+S2)
        → /opt/gpt-sovits/custom_weights/*.pth
          → gpt-sovits-backend (inference on :9880)
            → nightly_tts_trainer.py (evaluate, retrain if needed)
```

### Service Coordination

- **Before training**: The `finetune-gpt-sovits.yml` playbook stops both `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory (shared between CPU and GPU).
- **After training**: Weights are copied into `custom_weights/`; the inference services are restarted to load the new model.
- **On z170n**: The `run_training.sh` wrapper detects if `ll

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:38 AM EST.*
