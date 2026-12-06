# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the "Great Sage" — across two machines: **orin-nano** (NVIDIA Jetson Orin Nano, primary GPU training and inference) and **pi4-worker-01** (Raspberry Pi 4, lightweight fallback). The system uses **GPT-SoVITS v2** for high-quality voice cloning on the Orin Nano and **Piper** (ONNX-based) as a lighter-weight server on the Pi 4. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host | Path / Service | Purpose |
|-----------|------|----------------|---------|
| GPT-SoVITS v2 engine | orin-nano | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | orin-nano | `/opt/gpt-sovits/venv` | Isolated Python 3.10 environment with CUDA 12.6 wheels |
| Training dataset | orin-nano | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage voice clips (WAV) + training lists |
| Isolated source audio | orin-nano | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems from anime source |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | orin-nano | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | orin-nano | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP, cadence normalization, weight hot-swap |
| Nightly training script | orin-nano | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Autonomous fine-tune + eval + promote loop |
| systemd timer | orin-nano | `raphael-tts-nightly-train.timer` | Triggers training daily at 03:00 |
| GPT-SoVITS backend | orin-nano | `gpt-sovits-backend` (systemd) | Inference API on port **9880** |
| Raphael TTS service | orin-nano | `raphael-tts` (systemd) | Adapter/sidecar service |
| Piper TTS server | pi4-worker-01 | `/opt/piper/server.py` | Lightweight ONNX TTS (en_US-amy-medium) with Raphael DSP |

---

## 2. What Each Service Does in Plain English

### GPT-SoVITS Engine (orin-nano)
The core neural TTS model. It takes text + a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform).

### TTS Adapter / Sidecar (`tts_adapter_server.py`)
A FastAPI application that sits in front of the raw GPT-SoVITS backend. It:
- Normalizes "Great Sage" cadence (e.g., converts `"Notice. "` → `"Notice, "` for natural phrasing).
- Hot-swaps GPT and SoVITS weights via the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints when a new best checkpoint is promoted.
- Streams audio chunks back to callers (4 KB chunks from the backend).
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Training Loop (`autonomous_voice_optimizer.py` / `nightly_tts_trainer.py`)
Runs at 03:00 daily. It:
1. Fine-tunes S1 and S2 stages on the 8 verified clips.
2. Generates candidate WAVs from 3 benchmark prompts.
3. Evaluates candidates using MFCC profile similarity against a reference clip.
4. If the new model scores better than the current best, promotes the weights and updates `best_voice_profile.json`.
5. Restarts the inference backend with new weights.

### Fine-Tune Playbook (`run_sage_finetune.py`)
A manual/one-shot script that performs the full 5-step training pipeline: phoneme extraction → BERT feature extraction → S2 training → S1 training → weight export. Used for initial training or major re-tuning.

### Piper Server (pi4-worker-01)
A lightweight fallback TTS using ONNX Runtime on CPU. Applies custom "Raphael DSP" post-processing: +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer effect (18% wet). Serves WAV over HTTP.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones GPT-SoVITS repo, builds Python venv with Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126) |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory exists, runs fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, configures systemd oneshot service + timer at 03:00 |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper server script with Raphael DSP, restarts service |

### Systemd Units & Timer

```
raphael-tts-nightly-train.service (Type=oneshot, User=maynard)
  ExecStart: /opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
  Environment: LD_LIBRARY_PATH set for CUDA 12.6, cuDNN, NVIDIA libs on aarch64

raphael-tts-nightly-train.timer
  OnCalendar: daily at 03:00
  Enabled & started
```

### Port & Data Flow Map

```
[Client] → :8080 (adapter) → :9880 (GPT-SoVITS backend) → WAV stream
                                      ↑
[Nightly Timer 03:00] → train script → writes new weights → hot-swap via /set_*_weights
```

- **Port 9880**: GPT-SoVITS inference API (local only, on orin-nano)
- **Adapter**: Proxies `/v1/audio/speech`, handles weight management and cadence normalization
- **Training data flow**: Source clips in `/opt/raphael-tts-dataset/isolated` → trimmed/resampled to 32 kHz mono WAV in `train_sage/wavs/` → fed to GPT-SoVITS training pipeline → output weights in `/opt/gpt-sovits/custom_weights/`

### Key Pretrained Models Used

| Model | Path | Role |
|-------|------|------|
| S2 GAN | `gsv-v2final-pretrained/s2G2333k.pth` | Base semantic-to-waveform |
| S2 Discriminator | `gsv-v2final-pretrained/s2D2333k.pth` | Training discriminator |
| S1 BERT | `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` | Text-to-semantic |
| Chinese RoBERTa | `chinese-roberta-wwm-ext-large` | BERT feature extraction |
| Chinese HuBERT | `chinese-hubert-base` | Audio feature extraction |

The entire pipeline is fully automated: nightly training runs unattended, evaluates quality via MFCC cosine similarity, and only promotes weights that beat the current best — ensuring the voice never regresses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:38 UTC.*
