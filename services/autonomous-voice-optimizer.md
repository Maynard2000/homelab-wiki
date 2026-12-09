# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Inference/training Python env |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Dataset mining environment |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extract & align training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAVs, lists, experiment logs |
| Experiment logs | `…/train_sage/logs/raphael_sage/` | Per-experiment checkpoints |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `…/custom_weights/best_voice_profile.json` | JSON snapshot of best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Eval WAVs and history |
| History log | `…/nightly_eval/history.jsonl` | JSONL record of every run |
| TTS backend API | `127.0.0.1:9880` | Running GPT-SoVITS inference |

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`) that GPT-SoVITS can consume.

### 2. Training Pipeline

The optimizer invokes GPT-SoVITS training via subprocess calls using the dedicated venv (`/opt/gpt-sovits/venv/bin/python3`). Experiments are logged under `logs/raphael_sage/`. Each experiment produces model checkpoints that can be promoted.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate parameter combinations (learning rate, batch size, epochs, etc.), trains each configuration, and evaluates the resulting voice against a fixed set of benchmark prompts.

### 4. Nightly Evaluation

A set of three benchmark prompts is synthesized using the TTS backend at `127.0.0.1:9880`. The output WAVs are scored using:

- **Word accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcribed words.
- **Audio fingerprinting** — a log-mel-band spectral fingerprint (24 bands, mean + std) is computed from each WAV to detect drift or degradation over time.

Results are appended to `history.jsonl` for longitudinal tracking.

### 5. Weight Promotion

When a new configuration scores higher than the current best, the optimizer copies the winning checkpoints into `/opt/gpt-sovits/custom_weights` and updates `best_voice_profile.json` with the winning hyperparameters.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages systemd units directly via:

```python
def svc_ctl(action: str, unit: str):
    subprocess.run(["sudo", "/bin/systemctl", action, unit], check=True)
```

This allows it to restart the TTS backend between training runs or after weight promotion.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`
2. **Training** → reads the training list, writes checkpoints to `logs/raphael_sage/`
3. **Evaluation** → calls `127.0.0.1:9880` to synthesize benchmark prompts, scores output
4. **Promotion** → copies best weights to `custom_weights/`, updates profile JSON
5. **Restart** → signals the TTS backend to reload new weights

### Environment Setup

All subprocess calls inject `PYTHONPATH` pointing to the GPT-SoVITS repo root and its `GPT_SoVITS` subdirectory, ensuring imports resolve correctly regardless of the caller's working directory.

### Related: Kokoro TTS (Orin Node)

The homelab also runs a **Kokoro-82M** TTS engine deployed via the `deploy-orin-kokoro.yml` playbook. It exposes:

- `GET /health` — returns engine status, voice name, and DSP config
- `POST /v1/audio/speech` — OpenAI-compatible synthesis endpoint accepting `input`, `voice`, and `response_format`

This is a separate, lighter-weight TTS path from the GPT-SoVITS pipeline and serves as a fallback or secondary voice option.

### Related: Training on Z170N

The `deploy_raphael_train_z170n.yml` playbook handles audio preprocessing on the Z170N node, including:

- FFmpeg normalization (loudness to −16 LUFS, peak −1.0 dBTP, silence removal at −32 dB threshold)
- ECAPA-TDNN speaker verification filtering via SpeechBrain
- Whisper transcription alignment via faster-whisper

This ensures only clean, verified speech data enters the training pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:11 AM EST.*
