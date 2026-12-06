# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path | Purpose |
|-----------|------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code (GPT + SoVITS stages) |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for inference/training |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Separate environment for dataset mining |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extracts and aligns training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAV files, training lists, experiment logs |
| Experiment logs | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` | Per-experiment training checkpoints |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | JSON snapshot of the current best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Evaluation WAVs and history log |
| History log | `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` | JSONL record of every nightly run |
| TTS backend API | `127.0.0.1:9880` | Running GPT-SoVITS inference server |

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Before training, the optimizer runs the mining script to extract fresh audio segments from source material and align them with transcripts. This keeps the training data up to date as new reference audio is added. It is invoked via the dataset venv's Python interpreter and only runs if both the script and interpreter exist on disk.

### 2. Model Training (`prepare_and_train`)

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` (including a `logs_s2_v2` subdirectory for the SoVITS stage) and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` package directory so imports resolve correctly.

### 3. TTS Inference via Backend API

The optimizer communicates with the running GPT-SoVITS backend over HTTP on port **9880**. It uses these key endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=…` | GET | Hot-swap the GPT model weights |
| `/set_sovits_weights?weights_path=…` | GET | Hot-swap the SoVITS model weights |
| `/tts` | POST (JSON body) | Synthesize speech from text + parameters |

The `/tts` payload includes: `text`, `text_lang`, `ref_audio_path`, `prompt_text`, `prompt_lang`, `top_k`, `top_p` (fixed at 0.85), `temperature`, `text_split_method` ("cut1"), `batch_size` (2), `speed_factor`, `media_type` ("wav"), `streaming_mode` (false), and `parallel_infer` (true).

### 4. Hyperparameter Grid Sweep

The optimizer iterates over a combinatorial grid of `(gpt_weights, sovits_weights, temperature, top_k, speed_factor)` tuples generated via `itertools`. For each combination it hot-swaps weights via the backend API, then synthesizes all three benchmark prompts and measures quality.

### 5. Evaluation Metrics

Each candidate configuration is scored on three axes:

- **Word Accuracy** — Computed via a custom Levenshtein-distance-based word accuracy function. The expected text is compared against Whisper's transcription of the generated WAV (with VAD filtering). The score is `1.0 − WER`, clamped to zero.
- **Speaker Similarity** — A fingerprint vector is extracted from each WAV using a log-mel-band energy profile (24 bands, mean + std, L2-normalized). Cosine similarity between candidate and reference fingerprints yields the score.
- **RTF (Real-Time Factor)** — Wall-clock synthesis time divided by audio duration, measuring inference speed.

### 6. Benchmark Prompts

Three fixed sentences are used every night to ensure consistent comparison:

1. *"Notice, all cluster worker nodes are online and operating within nominal thermal thresholds."*
2. *"Answer, the probability of successful packet routing across the primary interface is ninety-nine point four percent."*
3. *"Confirmed, analysis of the target microcontroller firmware is complete. Zero anomalies detected."*

### 7. Promotion Logic

After the sweep, the best candidate's composite score is compared against the `best_score` from the history log (`history.jsonl`). If it exceeds the prior best, the optimizer:

1. Writes the winning config (weights paths, temperature, top_k, speed_factor, reference audio, prompt text) to `best_voice_profile.json`.
2. Saves the first benchmark WAV as `latest_morning_sample.wav` in the eval directory.
3. Appends a JSONL record to `history.jsonl` with timestamp, promotion flag, prior best score, new best score, and full candidate metadata.

### 8. Service Control

The script includes a `svc_ctl` helper that wraps `sudo systemctl` calls, allowing it to restart or manage systemd units (e.g., the TTS backend) as part of the pipeline lifecycle.

---

## How It Is Deployed and Wired Together

### Data Flow

```
┌─────────────────┐     ┌──────────────────────┐     ┌────────────────────┐
│  Source Audio   │────▶│  mine_and_align_sage │────▶│  train_sage/wavs/  │
│  (reference)    │     │  (dataset venv)      │     │  + sage_train.list │
└─────────────────┘     └──────────────────────┘     └────────┬───────────┘
                                                              │
                                                              ▼
                                                   ┌─────────────────────┐
                                                   │  GPT-SoVITS Training │
                                                   │  (gpt-sovits venv)   │
                                                   └────────┬────────────┘
                                                            │
                                                            ▼
                                                   ┌─────────────────────┐
                                                   │  Experiment Logs     │
                                                   │  logs/raphael_sage/  │
                                                   └────────┬────────────┘
                                                            │
                                                            ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                    autonomous_voice_optimizer.py                          │
│                                                                           │
│  1. Grid sweep: itertools over (weights, temp, top_k, speed)             │
│  2. Hot-swap weights via :9880/set_gpt_weights, /set_sovits_weights      │
│  3. Synthesize 3 benchmark prompts via :9880/tts                         │
│  4. Score: word accuracy (Whisper), speaker sim (fingerprint), RTF       │
│  5. Promote best → best_voice_profile.json + history.jsonl               │
└───────────────────────────────────────────────────────────────────────────┘
```

### Port and Network

The only network dependency is the local TTS backend at `127.0.0.1:9880`. All HTTP calls use short timeouts (30s for weight swaps, 60s for synthesis). No external network access is required during evaluation.

### Filesystem Layout at Runtime

- **Inputs**: WAV files in `train_sage/wavs/`, reference audio paths stored in the voice profile.
- **Outputs**: Candidate WAVs written as `cand_{idx}_{p_idx}.wav` in the nightly eval directory during scoring.
- **Persistent state**: `best_voice_profile.json` (current best config) and `history.jsonl` (append-only run log) are the two files that survive between nightly cycles and determine whether promotion occurs.

### Execution Model

The script is a standalone Python 3 program invoked periodically (nightly). It uses `subprocess.run` with `check=True` for training and mining steps, meaning any failure halts the pipeline. The grid sweep and evaluation run in-process using `urllib.request` for HTTP and `numpy` for audio fingerprinting.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:17 UTC.*
