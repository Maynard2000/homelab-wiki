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

## 2. What Each Service Does (Plain English)

- **GPT-SoVITS v2** — The primary TTS engine. It takes a short reference audio clip of the Great Sage's voice and synthesizes new speech in that voice from arbitrary text. It uses a two-stage architecture: a semantic token model (S1) and a VITS-based acoustic/vocoder model (S2).
- **Dataset Miner (`mine_and_align_sage.py`)** — Extracts isolated vocal stems from source audio using UVR/MDX-Net separation, then strictly aligns transcripts to clips so only verified, clean utterances enter the training set.
- **Fine-Tune Runner (`run_sage_finetune.py`)** — Orchestrates the full 5-step GPT-SoVITS fine-tuning pipeline: phoneme/BERT extraction → S2 data prep → S2 model training → S1 model training → weight export to `custom_weights/`.
- **Nightly Trainer (`nightly_tts_trainer.py`)** — The autonomous quality loop. It synthesizes benchmark prompts, extracts MFCC profiles from both reference and candidate audio, computes cosine similarity, and decides whether to trigger retraining. It maintains `state.json` and `history.jsonl` for tracking.
- **Piper Pipeline (`z170n`)** — An alternative lightweight TTS path using the Piper engine with transfer learning from the `en_US-amy-medium` base checkpoint. Deployed via Ansible; pauses `llama-server` during training to free VRAM.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `mine-sage-dataset.yml` | `orin-nano` | Copy & run dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services, run fine-tune |
| `fix_jetson_units.yml` | `orin-nano` | Fix nightly training env |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |

### Data Flow & Ports

1. **Dataset mining** produces isolated vocal WAVs in `/opt/raphael-tts-dataset/isolated/`.
2. **Fine-tuning** reads those clips, writes training lists, and outputs weights to `/opt/gpt-sovits/custom_weights/`.
3. **Inference** (`raphael-tts` service on port **9880**) loads the latest weights and serves a TTS API.
4. **Nightly eval** hits `http://127.0.0.1:9880` with benchmark prompts, compares MFCC vectors (20 coefficients, mean+std = 40-dim), and triggers retraining if quality drops below threshold.
5. **Weight backup** — previous weights are copied to `backup_prev/` before each new training run, enabling rollback.

### Memory Management

The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` before training begins, freeing the Orin Nano's unified memory for the training workload. On `z170n`, the `run_training.sh` wrapper pauses `llama-server` to reclaim discrete VRAM.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline's goal — synthesizing the Great Sage's voice from text |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Audio fingerprint used to compare voice quality between reference and generated clips |
| **VITS** | Variational Inference with Text-to-Speech | The neural architecture underlying GPT-SoVITS's acoustic model (S2 stage) |
| **BERT** | Bidirectional Encoder Representations from Transformers | Extracts semantic/phoneme features from text before acoustic modeling |
| **IaC** | Infrastructure as Code | All deployments use Ansible playbooks — no manual SSH configuration |
| **VRAM** | Video RAM | GPU memory; training must pause inference services to avoid OOM |
| **OOM** | Out of Memory | The failure mode prevented by stopping services before training |
| **UVR** | Universal Voice Remover | Tool used to isolate vocals from source audio for clean training data |
| **DSP** | Digital Signal Processing | The broader category of audio manipulation (highpass filtering, silence removal) |
| **RAG** | Retrieval-Augmented Generation | The wiki sync pipeline (`sync_rag`) keeps documentation current alongside code commits |
| **KV-cache** | Key-Value Cache | Inference memory that must be freed during training on resource-constrained nodes |
| **WAV** | Waveform Audio File Format | The audio container format used throughout the pipeline (32kHz, mono, PCM 16-bit) |
| **PCM** | Pulse Code Modulation | Raw digital audio encoding; `pcm_s16le` = 16-bit signed little-endian |
| **S1 / S2** | Stage

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:58 AM EST.*
