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

### 2. Benchmark Prompts & Evaluation

The optimizer uses a fixed set of **benchmark prompts** — three technical sentences that stress-test pronunciation of numbers, technical jargon, and cadence. Each nightly cycle synthesizes these prompts through the running TTS backend at `127.0.0.1:9880`, then scores the output on two axes:

- **Word Accuracy** — A dynamic-programming edit-distance comparison between the expected text and the STT transcription of the synthesized audio. This catches mispronunciations and dropped words.
- **Audio Fingerprinting** — A 24-band log-mel-style spectral fingerprint (frame length 25 ms, hop 10 ms, 1024-point FFT) is computed from each WAV. The fingerprint is L2-normalized and compared across runs to detect drift or regression in timbre.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate a combinatorial grid of GPT-SoVITS hyperparameters (e.g., learning rate, batch size, epochs, diffusion steps). Each combination is trained as a separate experiment under `…/logs/raphael_sage/`, producing checkpoint weights.

### 4. Promotion Logic

After all experiments complete, the optimizer scores each candidate's checkpoint against the benchmark prompts. The best-performing configuration's weights are copied into `/opt/gpt-sovits/custom_weights`, and a JSON snapshot (`best_voice_profile.json`) records the winning hyperparameters. The TTS backend service is then restarted via `systemctl` to pick up the new weights.

### 5. History Tracking

Every run appends a JSON line to `history.jsonl` in the nightly eval directory, capturing the timestamp, hyperparameters, scores, and whether promotion occurred. This provides a full audit trail for trend analysis.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages the TTS backend through `systemctl` calls (`svc_ctl` function), issuing restart or reload actions on the GPT-SoVITS inference service. The backend listens on `127.0.0.1:9880`.

### Environment & Paths

- `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory so that model imports resolve correctly.
- Two separate virtualenvs are used: one for inference/training (`/opt/gpt-sovits/venv`) and one for dataset mining (`/opt/raphael-tts-dataset/venv`). This isolates dependency conflicts between the mining tools and the model code.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `train_sage/`
2. **Training** → grid sweep writes checkpoints to `logs/raphael_sage/`
3. **Evaluation** → best checkpoint loaded into backend at `:9880`, benchmark prompts synthesized
4. **Scoring** → word accuracy + fingerprint comparison against history
5. **Promotion** → winning weights copied to `custom_weights/`, profile JSON updated
6. **Restart** → `systemctl` restarts the TTS service to serve new weights

### Recent Hardening (from Git history)

Recent commits have added a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) to the harness, **2-stage stall abort** logic for the watchdog, **ticket deduplication** with max-sequence IDs, and **secret redaction** to prevent credential leakage in logs. The RAG sync pipeline now includes OtterWiki and sends deleted document paths during incremental syncs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability being optimized — converting text to Raphael's voice |
| **STT** | Speech-to-Text | Used in evaluation to transcribe synthesized audio back to text for word-accuracy scoring |
| **RVC** | Retrieval-based Voice Conversion | The neural voice conversion stage (Hop 2) that transforms base TTS prosody into Raphael's target voice |
| **FFT** | Fast Fourier Transform | The 1024-point transform used in audio fingerprinting to analyze spectral content |
| **JSONL** | JSON Lines | The format for `history.jsonl` — one JSON object per line, ideal for append-only logs |
| **WAV** | Waveform Audio File | The uncompressed audio format used for both training data and evaluation output |
| **RMS** | Root Mean Square | Used in fingerprinting to identify active (non-silent) speech frames |
| **L2** | L2 Norm (Euclidean) | The normalization applied to spectral fingerprints to make comparisons scale-invariant |
| **JSON** | JavaScript Object Notation | The format for `best_voice_profile.json`, storing the winning hyperparameter set |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — the RVC model runs on `cuda:0` |
| **VRAM** | Video RAM | GPU memory; the RVC service co-resides with `llama-server` at ~10.5 GiB of 11.2 GiB available |
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks (e.g., `deploy-orin-kokoro.yml`) to deploy and configure services reproducibly |
| **RAG** | Retrieval-Augmented Generation | The knowledge pipeline synced via Qdrant; voice optimizer docs are indexed for retrieval |
| **KV-cache** | Key-Value Cache | GPU memory used by `llama-server` (`--ctx-size 8192`) that competes with RVC for VRAM |
| **MoE** | Mixture of Experts | An LLM architecture pattern; relevant context for understanding VRAM budgeting on shared GPU |
| **OOM** | Out of Memory | The failure mode to avoid when co-locating R

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:12 AM EST.*
