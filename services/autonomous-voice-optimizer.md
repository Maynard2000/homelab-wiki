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

### 2. Benchmark Synthesis & Evaluation

The optimizer synthesizes three fixed benchmark prompts through the live GPT-SoVITS backend at `127.0.0.1:9880`. Each generated WAV is scored on two axes:

- **Word Accuracy** — A dynamic-programming edit-distance comparison between the expected text and the STT transcription of the output. This catches mispronunciations, dropped words, and hallucinations.
- **Fingerprint Similarity** — A spectral fingerprint (24-band log-mel mean + std) is computed for each WAV. The cosine similarity between the candidate fingerprint and a reference fingerprint detects timbre drift across retraining runs.

Results are appended to `history.jsonl` as a JSONL record with timestamp, scores, and the hyperparameter set used.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate a combinatorial grid of training hyperparameters (learning rate, batch size, epochs, etc.). For each combination it:

1. Stops the running TTS service via `systemctl`.
2. Launches a GPT-SoVITS training run inside the experiment directory.
3. Restarts the backend, synthesizes the benchmark prompts, and scores them.
4. Records everything in the history log.

### 4. Best-Config Promotion

After the sweep completes, the optimizer selects the configuration with the highest combined score. It copies the winning model weights into `/opt/gpt-sovits/custom_weights` and writes `best_voice_profile.json` — a JSON snapshot of the winning hyperparameters — so the live inference service always loads the latest champion.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages the TTS backend through `systemctl` calls wrapped in a `svc_ctl()` helper. It issues `stop` and `restart` actions on the GPT-SoVITS systemd unit to safely swap model weights and reinitialize inference.

### Python Environment Isolation

Two separate virtualenvs prevent dependency conflicts:

- **GPT-SoVITS venv** (`/opt/gpt-sovits/venv/bin/python3`) — runs training and inference; `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` package directory.
- **Dataset venv** (`/opt/raphael-tts-dataset/venv/bin/python`) — runs the mining script independently, keeping audio-processing libraries isolated from the model stack.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS reads the training list, writes checkpoints to `…/logs/raphael_sage/`.
3. **Evaluation** → benchmark prompts are sent to `127.0.0.1:9880`; output WAVs are scored and logged to `history.jsonl`.
4. **Promotion** → best weights copied to `custom_weights/`; `best_voice_profile.json` updated.

### RAG Sync Integration

Recent commits show the optimizer's outputs are now included in the lab's RAG sync pipeline (`sync_rag`), which pushes updated documentation and voice artifacts into Qdrant on every commit. Deleted document paths are also sent during incremental syncs to keep the vector store clean.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text to Raphael's voice |
| STT | Speech-to-Text | Used in evaluation to transcribe synthesized audio and measure word accuracy |
| RVC | Retrieval-based Voice Conversion | A neural voice conversion model (`great_sage_en.pth`) used in Hop 2 of the voice pipeline |
| RAG | Retrieval-Augmented Generation | The optimizer's artifacts are synced into the lab's RAG vector store (Qdrant) |
| JSONL | JSON Lines | The history log format — one JSON object per line, ideal for append-only evaluation records |
| API | Application Programming Interface | The TTS backend exposes an HTTP API on port 9880 for synthesis requests |
| WAV | Waveform Audio File Format | The standard audio container used for training data and evaluation output |
| JSON | JavaScript Object Notation | Used for the voice profile snapshot and structured logging |
| DP | Dynamic Programming | The algorithm behind word-accuracy scoring (edit-distance matrix) |
| RMS | Root Mean Square | Used in fingerprint computation to identify active speech frames |
| FFT | Fast Fourier Transform | Converts audio frames to the frequency domain for spectral fingerprinting |
| VRAM | Video RAM | GPU memory — the RVC model co-resides with `llama-server` at ~10.5 GiB of 11.2 GiB VRAM |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference acceleration |
| IVF | Inverted File Index | The index structure (`IVF298`) used by the RVC model for efficient retrieval |
| systemd | System and Service Manager | Linux init system — the optimizer controls services via `systemctl` |
| venv | Virtual Environment | Python's built-in package isolation mechanism, used to separate dependencies |
| cosine similarity | — | A measure of vector alignment (0–1); used to compare spectral fingerprints across runs |
| hyperparameter | — | A configurable training setting (e.g., learning rate) that the optimizer sweeps to find the best voice quality |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:04 PM EST.*
