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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material the model trains on.

### 2. Benchmark Prompts

Three fixed sentences are used every evaluation cycle:

- *"Notice, all cluster worker nodes are online and operating within nominal thermal thresholds."*
- *"Answer, the probability of successful packet routing across the primary interface is ninety-nine point four percent."*
- *"Confirmed, analysis of the target microcontroller firmware is complete. Zero anomalies detected."*

These are spoken by the TTS backend, then transcribed back and scored for word accuracy using a Levenshtein distance algorithm.

### 3. Audio Fingerprinting (`load_fingerprint`)

Each generated WAV is analyzed with a 25 ms frame / 10 ms hop windowed FFT. The script computes 24 log-mel-style frequency bands, extracts mean and standard deviation per band, and produces a 48-dimensional normalized vector. This fingerprint lets the optimizer compare spectral characteristics across experiments without re-listening to audio.

### 4. Word Accuracy Scoring (`word_accuracy`)

A dynamic-programming edit-distance function normalizes both expected and actual text to lowercase alphanumeric tokens, then computes the minimum number of insertions, deletions, and substitutions. The result is a 0–1 score per benchmark prompt.

### 5. Service Control (`svc_ctl`)

The script calls `sudo systemctl` to restart or reload the GPT-SoVITS inference service when new weights are promoted, ensuring the live TTS endpoint at `127.0.0.1:9880` picks up the latest model.

---

## How It Is Deployed and Wired Together

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS training runs inside `/opt/gpt-sovits/repo` using the dataset venv, writing checkpoints to `…/logs/raphael_sage/`.
3. **Evaluation** → The optimizer sends `BENCHMARK_PROMPTS` to the TTS backend at `127.0.0.1:9880`, captures output WAVs, fingerprints them, transcribes them, and scores word accuracy.
4. **Promotion** → If a new experiment scores higher than the current best, its weights are copied to `/opt/gpt-sovits/custom_weights/`, `best_voice_profile.json` is updated, and the TTS service is restarted via `systemctl`.
5. **History** → Every run appends a JSON line to `…/nightly_eval/history.jsonl` for longitudinal tracking.

### Ports & Services

- **GPT-SoVITS inference** listens on `127.0.0.1:9880` (localhost only, no external exposure).
- The optimizer communicates with this endpoint via `urllib.request` over HTTP.
- No additional ports are opened; all file I/O is local to `/opt/`.

### Environment & Dependencies

- `PYTHONPATH` is set to include both `/opt/gpt-sovits/repo` and its `GPT_SoVITS` subdirectory so the training code resolves imports correctly.
- NumPy is used for audio fingerprinting and spectral analysis.
- PyYAML (`yaml`) is imported for config parsing.
- The script uses only standard-library HTTP (`urllib`) for API calls — no external HTTP client dependency.

### Recent Hardening (from Git history)

- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe mutations during automated runs.
- **2-stage stall abort** in the watchdog prevents hung training jobs from blocking the pipeline indefinitely.
- **Ticket dedup and max-seq IDs** ensure that if the optimizer files issues (e.g., failed evaluations), duplicate tickets are not created.
- **Secret redaction** prevents sensitive values (API keys, paths with credentials) from leaking into logs or tickets.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) refactored into the harness for clearer orchestration logic.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| STT | Speech-to-Text | Used in evaluation to transcribe generated audio back to text for scoring |
| FFT | Fast Fourier Transform | Mathematical transform used in audio fingerprinting to analyze frequency content |
| JSONL | JSON Lines | File format for the history log — one JSON object per line, easy to append and parse |
| API | Application Programming Interface | The HTTP endpoint at `:9880` that the optimizer calls to get synthesized audio |
| WAV | Waveform Audio File | Standard uncompressed audio format used for training data and evaluation output |
| GPU | Graphics Processing Unit | Hardware accelerator required for neural TTS training and inference |
| RVC | Retrieval-based Voice Conversion | Secondary voice conversion stage (Hop 2) that transforms base TTS into Raphael's target voice |
| VRAM | Video RAM | Memory on the GPU; the RVC service co-resides with llama-server at ~10.5 GB |
| IaC | Infrastructure as Code | The homelab uses Ansible playbooks (e.g., `deploy-orin-kokoro.yml`) to deploy and configure services reproducibly |
| Levenshtein Distance | Edit distance between two sequences | Algorithm used in `word_accuracy()` to score how close the transcribed output is to the expected text |
| RMS | Root Mean Square | Audio energy measure used to identify active (non-silent) frames during fingerprinting |
| JSON | JavaScript Object Notation | Lightweight data format used for `best_voice_profile.json` and config files |
| systemd | Linux service manager | Controls lifecycle of the TTS inference service via `systemctl` commands |
| venv | Virtual Environment | Isolated Python environments preventing dependency conflicts between mining

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:53 PM EST.*
