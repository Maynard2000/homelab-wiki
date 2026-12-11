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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material the model trains on — short, labelled audio clips paired with their transcriptions.

### 2. Nightly Evaluation Cycle

The optimizer synthesizes three fixed benchmark prompts through the live TTS backend at `127.0.0.1:9880`. Each prompt is a technical-sounding sentence chosen to stress-test prosody, pacing, and clarity:

- *"Notice, all cluster worker nodes are online and operating within nominal thermal thresholds."*
- *"Answer, the probability of successful packet routing across the primary interface is ninety-nine point four percent."*
- *"Confirmed, analysis of the target microcontroller firmware is complete. Zero anomalies detected."*

Each synthesis run is scored on **word accuracy** (using a Levenshtein distance algorithm against the expected text) and a **spectral fingerprint** — a 48-dimensional vector derived from log-mel frequency bands that captures the timbral character of the output. Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate a combinatorial grid of GPT-SoVITS hyperparameters (e.g., learning rate, batch size, epochs, speaker embedding weight). For each combination it:

1. Restarts the GPT-SoVITS training process via `subprocess.run` with the candidate parameters.
2. Monitors experiment logs under `…/logs/raphael_sage/` for convergence.
3. Synthesizes the benchmark prompts with the new checkpoint.
4. Scores the output against the current best fingerprint and word-accuracy baseline.

### 4. Model Promotion

When a candidate configuration outperforms the incumbent on both metrics, the optimizer:

- Copies the winning checkpoint weights into `/opt/gpt-sovits/custom_weights`.
- Writes a `best_voice_profile.json` snapshot capturing the winning hyperparameters.
- Restarts the TTS backend service via `sudo systemctl restart` so the new weights go live immediately.

### 5. Audio Fingerprinting (`load_fingerprint`)

A custom DSP routine that computes a normalized spectral signature from a WAV file. It applies a Hann window, extracts 24 log-frequency bands, and concatenates per-band mean and standard deviation into a 48-element vector. This fingerprint is compared across runs to detect timbral drift or regression — even when word accuracy stays constant.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages the GPT-SoVITS inference backend through `systemctl`. The `svc_ctl` helper wraps `sudo /bin/systemctl <action> <unit>`, allowing the script to stop, start, or restart the TTS service between training runs and promotion cycles.

### Environment and Paths

All paths are hardcoded as `pathlib.Path` constants at the top of the script. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory so that model imports resolve correctly during training subprocesses.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS consumes the training list, writes checkpoints to `…/logs/raphael_sage/`.
3. **Evaluation** → optimizer hits `127.0.0.1:9880`, synthesizes benchmark prompts, scores output.
4. **Promotion** → best weights copied to `custom_weights/`, profile JSON updated, service restarted.
5. **History** → every run's scores appended to `history.jsonl` for trend analysis.

### Recent Changes

Recent commits have focused on **hardening** the pipeline: a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) was extracted into the harness, ticket deduplication and max-sequence IDs were added for watchdog reliability, and secret redaction was implemented. The RAG sync pipeline now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the optimizer's knowledge base current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| STT | Speech-to-Text | Upstream pipeline that feeds transcription data for training alignment |
| RVC | Retrieval-based Voice Conversion | Neural voice conversion model (`great_sage_en.pth`) used in Hop 2 of the voice pipeline |
| DSP | Digital Signal Processing | The fingerprinting routine uses DSP techniques (FFT, windowing, spectral analysis) |
| FFT | Fast Fourier Transform | Converts time-domain audio frames into frequency-domain spectra for fingerprinting |
| JSONL | JSON Lines | One JSON object per line — used for append-friendly history logging |
| API | Application Programming Interface | The TTS backend exposes an HTTP API at port 9880 |
| WAV | Waveform Audio File | Standard uncompressed audio format for training data and eval output |
| VRAM | Video RAM | GPU memory — the RVC model co-resides with llama-server at ~10.5 GiB |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference acceleration |
| IaC | Infrastructure as Code | Deployment playbooks (e.g., `deploy-orin-kokoro.yml`) automate service setup |
| RAG | Retrieval-Augmented Generation | Knowledge sync pipeline keeps optimizer context current with wiki changes |
| KV-cache | Key-Value Cache | GPU memory context for LLM inference; co-tenancy with RVC affects VRAM budget |
| MoE | Mixture of Experts | Model architecture pattern relevant to the broader inference stack |
| OOM | Out of Memory | Critical failure mode when VRAM is exhausted by co-resident services |
| TTL | Time to Live | Relevant for cache invalidation in the RAG sync and service health checks |
| Levenshtein | — | Edit-distance algorithm used to compute word accuracy between expected and synthesized

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:41 AM EST.*
