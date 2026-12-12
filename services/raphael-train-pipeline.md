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

### GPT-SoVITS v2 (Primary Engine — orin-nano)

GPT-SoVITS is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and prosody. The pipeline fine-tunes the model on eight verified Great Sage vocal clips so that inference produces a consistent, character-accurate voice.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

This script mines raw audio sources, isolates vocals using UVR-MDX-NET, and performs strict transcript alignment to produce clean training pairs. It is deployed and executed via the `mine-sage-dataset.yml` Ansible playbook.

### Nightly Trainer (`nightly_tts_trainer.py`)

The nightly trainer is the autonomous quality loop. It:

1. **Synthesizes** candidate audio from three benchmark prompts via the local GPT-SoVITS inference API (`127.0.0.1:9880`).
2. **Evaluates** each candidate by extracting a 40-dimensional MFCC profile (20 coefficients × mean + std) and computing cosine similarity against a reference clip.
3. **Decides** whether to retrain based on quality thresholds stored in `state.json`.
4. **Triggers** `run_sage_finetune.py` when improvement is warranted, then backs up previous weights to `backup_prev/`.

### Fine-Tune Runner (`run_sage_finetune.py`)

Executes the five-stage GPT-SoVITS v2 fine-tuning pipeline:

- **Stage 1:** Extract phonemes & BERT features from prepared wavs
- **Stage 2:** Train the semantic (s2) model using pretrained `s2G2333k.pth` / `s2D2333k.pth`
- **Stage 3:** Train the acoustic (s1) model from `s1bert25hz` checkpoint
- **Stage 4:** G2PW (grapheme-to-phoneme) alignment
- **Stage 5:** Export final weights to `/opt/gpt-sovits/custom_weights`

Audio preprocessing uses `ffmpeg` with an 80 Hz highpass filter, resampling to 32 kHz mono PCM s16le.

### Piper Training Pipeline (Secondary — z170n)

An alternative TTS path using the Piper engine on the GTX 1080 Ti. Deployed via `deploy_raphael_train_z170n.yml`, it clones the Piper repo, installs a full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, demucs, librosa), downloads the `en_US-amy-medium` base checkpoint for transfer learning, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services, copy finetune script, run training |
| `fix_jetson_units.yml` | `orin-nano` | Fix nightly TTS training environment |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |

### Data Flow

```
Raw Audio Sources
  → mine_and_align_sage.py (UVR vocal isolation + alignment)
    → /opt/raphael-tts-dataset/isolated/ (clean vocal clips)
      → run_sage_finetune.py (ffmpeg prep → 5-stage GPT-SoVITS training)
        → /opt/gpt-sovits/custom_weights/ (deployed weights)
          → raphael-tts inference service (port 9880)
            → nightly_tts_trainer.py (eval loop → retrain if needed)
```

### Memory & Service Coordination

The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training begins. This is critical because the Orin Nano uses unified memory — inference and training cannot coexist without risking OOM. On z170n, the `run_training.sh` wrapper similarly pauses `llama-server` to free discrete VRAM.

### Nightly Eval State

- **`state.json`** — Tracks current quality score and last training timestamp
- **`history.jsonl`** — Append-only log of all evaluation runs (score, timestamp, decision)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline's goal — synthesizing Great Sage's voice from text |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Feature representation used to compare candidate audio

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:50 PM EST.*
