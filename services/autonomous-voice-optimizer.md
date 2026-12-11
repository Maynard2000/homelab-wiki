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

The optimizer uses a fixed set of **benchmark prompts** — three technical sentences that stress-test pronunciation of numbers, technical jargon, and cadence. Each nightly cycle synthesizes these prompts through the running GPT-SoVITS backend at `127.0.0.1:9880`, then scores the output.

### 3. Audio Fingerprinting (`load_fingerprint`)

A spectral fingerprint is computed from each generated WAV: the audio is framed (25 ms frames, 10 ms hop), a Hann window is applied, and a log-mel-like spectrum is reduced to a 48-dimensional vector (24 band means + 24 band standard deviations). This fingerprint enables fast similarity comparison between runs without re-listening to full audio.

### 4. Word Accuracy Scoring (`word_accuracy`)

A dynamic-programming edit-distance algorithm compares the expected benchmark text against the STT-transcribed output, producing a word-accuracy percentage. This is the primary quality metric the optimizer uses to decide whether a new configuration beats the current best.

### 5. Hyperparameter Sweep & Promotion

The optimizer iterates over a grid of GPT-SoVITS hyperparameters (learning rate, batch size, epochs, etc.), trains each candidate, evaluates it against the benchmark prompts, and if the new configuration scores higher than the current best, it:

- Copies the winning model weights into `/opt/gpt-sovits/custom_weights`
- Writes `best_voice_profile.json` with the winning hyperparameters
- Restarts the TTS backend via `systemctl` to load the new weights

### 6. Service Control

The script uses `svc_ctl()` to issue `systemctl` commands (restart, stop, start) against the GPT-SoVITS inference service, ensuring the backend picks up newly promoted weights without manual intervention.

---

## How It Is Deployed and Wired Together

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces `sage_train.list` + WAVs in `/opt/raphael-tts-dataset/train_sage/wavs/`
2. **Training** → GPT-SoVITS training loop reads the list, writes checkpoints to `…/logs/raphael_sage/`
3. **Evaluation** → Optimizer synthesizes benchmark prompts via the TTS backend at `127.0.0.1:9880`, fingerprints the audio, runs word-accuracy scoring
4. **Promotion** → Best weights copied to `custom_weights/`, profile JSON updated, service restarted

### Ports & Services

- **GPT-SoVITS inference API** listens on `127.0.0.1:9880` (localhost only, no external exposure)
- The optimizer communicates with this API via `urllib.request` (standard library HTTP)
- Systemd unit control is invoked via `sudo systemctl` for restart cycles

### Environment & Dependencies

- Two separate Python virtualenvs isolate the GPT-SoVITS runtime from the dataset mining tools
- `PYTHONPATH` is set to include both the repo root and `GPT_SoVITS/` subdirectory so imports resolve correctly
- NumPy is used for spectral fingerprinting and audio math; `yaml` is available for config parsing

### Nightly Cycle

The script is designed to run as a scheduled job (cron or systemd timer). Each run appends results to `history.jsonl`, creating an auditable trail of every evaluation — score, hyperparameters, and timestamp — enabling trend analysis across weeks of tuning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability being optimized — converting text into Raphael's spoken voice |
| **STT** | Speech-to-Text | Used in evaluation to transcribe generated audio back to text for word-accuracy scoring |
| **WAV** | Waveform Audio File | The raw audio format used for both training data and generated samples |
| **JSON** | JavaScript Object Notation | Format for the voice profile (`best_voice_profile.json`) and history log |
| **JSONL** | JSON Lines | One JSON object per line in `history.jsonl`, enabling efficient append-only logging |
| **API** | Application Programming Interface | The HTTP endpoint at `:9880` through which the optimizer sends text and receives audio |
| **RVC** | Retrieval-based Voice Conversion | A neural voice conversion model used downstream (Hop 2 in the voice pipeline) |
| **IVF** | Inverted File Index | The index structure used by the RVC model (`IVF298`) for efficient audio retrieval |
| **VRAM** | Video RAM | GPU memory; the RVC model co-resides with `llama-server` in ~10.5 GB of VRAM |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference acceleration |
| **FFT** | Fast Fourier Transform | The mathematical operation behind spectral fingerprinting (`np.fft.rfft`) |
| **RMS** | Root Mean Square | Used to identify active speech frames by energy threshold |
| **Hann** | Hann Window | A windowing function applied to audio frames to reduce spectral leakage before FFT |
| **DP** | Dynamic Programming | The algorithm behind word-accuracy edit-distance computation |
| **GPU** | Graphics Processing Unit | Hardware that accelerates both TTS inference and RVC conversion |
| **YAML** | YAML Ain't Markup Language | Config format parsed by the optimizer for hyperparameter grids |
| **HTTP** | HyperText Transfer Protocol | The protocol used to communicate with the TTS backend API |
| **URL** | Uniform Resource Locator | The address format (`127.0.0.1:9880`) used to reach the inference service |
| **SSH** | Secure Shell | Not directly used by the optimizer, but relevant for remote access to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:28 PM EST.*
