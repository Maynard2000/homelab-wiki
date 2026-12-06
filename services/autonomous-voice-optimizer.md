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

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` (including a `logs_s2_v2` subdirectory for the SoVITS stage) and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints that are later evaluated.

### 3. Hyperparameter Grid Sweep

The optimizer iterates over a grid of combinations: GPT weight file, SoVITS weight file, temperature, top-k, and speed factor. For each combination it:

1. Calls the TTS backend's `set_gpt_weights` and `set_sovits_weights` endpoints (via `urllib.request`) to hot-swap the active model weights.
2. Synthesizes three benchmark prompts through the `/tts` endpoint at `127.0.0.1:9880`, sending a JSON payload with the candidate's hyperparameters (temperature, top_k, top_p fixed at 0.85, speed_factor, text_split_method `cut1`, batch_size 2, parallel_infer enabled).
3. Saves each generated WAV to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

### 4. Evaluation Metrics

Each candidate's output is scored on three axes:

| Metric | How It's Measured |
|--------|-------------------|
| **Word Accuracy** | Whisper transcription of the generated WAV is compared against the expected text using a Levenshtein-based word accuracy formula (1 − WER). |
| **Speaker Similarity** | A fingerprint vector is extracted from each WAV (log-mel-style band means and standard deviations over 24 bands, RMS-filtered to active frames). Cosine similarity is computed between the candidate fingerprint and a reference fingerprint. |
| **RTF (Real-Time Factor)** | Wall-clock synthesis time divided by audio duration — lower is better. |

These are averaged across all benchmark prompts to produce a composite score for each grid candidate.

### 5. Promotion Logic

The optimizer reads the prior best score from `history.jsonl` (the highest `best_score` across all past runs). If the current best candidate's score exceeds the prior best, it is **promoted**:

- `best_voice_profile.json` is overwritten with the winning configuration (weights paths, hyperparameters, reference audio path, prompt text).
- The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.

A JSONL record is appended to `history.jsonl` with the timestamp, promotion flag, prior best, best score, and full candidate details.

### 6. Benchmark Prompts

Three fixed prompts are used every night to ensure consistent comparison:

1. *"Notice, all cluster worker nodes are online and operating within nominal thermal thresholds."*
2. *"Answer, the probability of successful packet routing across the primary interface is ninety-nine point four percent."*
3. *"Confirmed, analysis of the target microcontroller firmware is complete. Zero anomalies detected."*

---

## How It Is Deployed and Wired Together

### Execution Model

The script is a standalone Python 3 program. It uses `subprocess.run` for shell commands (training, service control via `sudo systemctl`) and `urllib.request` for HTTP calls to the TTS backend — no external HTTP libraries required.

### Service Control

The helper `svc_ctl(action, unit)` wraps `sudo systemctl` to restart or manage the GPT-SoVITS inference service when needed (e.g., after weight promotion).

### Network Topology

```
┌─────────────────────────────────────────────────┐
│  autonomous_voice_optimizer.py                  │
│                                                 │
│  1. subprocess → mine_and_align_sage.py         │
│  2. subprocess → GPT-SoVITS training            │
│  3. HTTP → 127.0.0.1:9880/set_gpt_weights      │
│  4. HTTP → 127.0.0.1:9880/set_sovits_weights   │
│  5. HTTP → 127.0.0.1:9880/tts (×3 prompts)     │
│  6. Whisper transcription (local)               │
│  7. Score → promote → write profile + history   │
└─────────────────────────────────────────────────┘
```

All communication with the TTS backend is over localhost HTTP on port **9880**. The optimizer never exposes this port externally; it is only reachable from the host itself.

### Data Flow Summary

| Step | Input | Output |
|------|-------|--------|
| Mining | Source audio | Aligned WAVs in `train_sage/wavs/` |
| Training | WAVs + `sage_train.list` | New weight checkpoints in `logs/raphael_sage/` |
| Grid eval | Weight files + benchmark prompts | Candidate WAVs in `nightly_eval/` |
| Scoring | Candidate WAVs + Whisper + reference fingerprint | Accuracy, similarity, RTF scores |
| Promotion | Best score vs. history | Updated `best_voice_profile.json` + `history.jsonl` |

### Key Dependencies

- **NumPy** — fingerprint extraction and similarity math
- **Whisper** — local speech-to-text for word accuracy scoring
- **PyYAML** — config parsing (imported at top level)
- **Standard library** — `urllib`, `wave`, `json`, `subprocess`, `pathlib`

The entire pipeline is self-contained on the host, requires no external API calls, and runs as a periodic (nightly) job. The promoted profile is consumed downstream by whatever service serves Raphael's voice at inference time, ensuring the lab always speaks with its best-ever configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:04 UTC.*
