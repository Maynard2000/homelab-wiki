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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material the TTS model trains on — paired audio/text segments that teach the model how Raphael should sound.

### 2. Benchmark Prompts & Evaluation

The optimizer uses a fixed set of **benchmark prompts** — three technical sentences that stress-test pronunciation of numbers, technical jargon, and cadence. Each nightly cycle synthesizes these prompts, then scores the output on two axes:

- **Word Accuracy** — A dynamic-programming edit-distance metric (Levenshtein-style) comparing the expected text against what a STT pass transcribes back from the synthesized audio. This catches mispronunciations and dropped words.
- **Audio Fingerprinting** — A spectral fingerprint (24-band log-mel-style vector from 25 ms frames with 10 ms hop) is computed for each generated WAV. This lets the optimizer detect drift between runs and compare candidate models against the current best.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to iterate over combinations of TTS hyperparameters (e.g., speed, temperature, top-k/top-p sampling settings). For each combination it:

1. Restarts the GPT-SoVITS backend (`svc_ctl("restart", …)`) with the new config.
2. Synthesizes the benchmark prompts via the backend API at `127.0.0.1:9880`.
3. Scores each result (word accuracy + fingerprint similarity).
4. Logs everything to `history.jsonl`.

### 4. Model Promotion

When a candidate configuration scores better than the current best (tracked in `best_voice_profile.json`), the optimizer:

- Copies the winning model weights into `/opt/gpt-sovits/custom_weights`.
- Writes the new `best_voice_profile.json` snapshot.
- Restarts the TTS service so the promoted weights go live immediately.

### 5. Retraining Loop

If mining produces new or updated audio, the optimizer triggers a GPT-SoVITS training run using the experiment name `raphael_sage`. Checkpoints land in `…/logs/raphael_sage/`. The optimizer then evaluates the new checkpoint against the existing best before deciding whether to promote.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages the TTS backend via `systemctl`:

```python
def svc_ctl(action: str, unit: str) ->
    subprocess.run(["sudo", "/bin/systemctl", action, unit], check=True)
```

This means the GPT-SoVITS inference server runs as a **systemd unit** and the optimizer has passwordless sudo for restart/stop/start actions on that unit.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS consumes the training list, outputs checkpoints to `logs/raphael_sage/`.
3. **Evaluation** → Optimizer hits `127.0.0.1:9880` (the running TTS API), synthesizes benchmark prompts, scores them.
4. **Promotion** → Best weights copied to `custom_weights/`, profile JSON updated, service restarted.
5. **History** → Every run appends a JSON line to `nightly_eval/history.jsonl` for longitudinal tracking.

### Environment & Dependencies

- The optimizer sets `PYTHONPATH` to include both the repo root and the `GPT_SoVITS` subdirectory so imports resolve correctly.
- It uses `numpy` for audio fingerprinting and spectral analysis.
- It uses `yaml` for config parsing and `urllib` for HTTP calls to the TTS backend — no heavy frameworks needed.
- Two separate virtualenvs are used: one for GPT-SoVITS inference/training, one for dataset mining. This isolates dependency conflicts.

### Voice Pipeline Context

The optimizer tunes the **Hop 2** voice in the homelab's two-hop TTS pipeline:

- **Hop 1** (`orin-nano:8880`, `raphael-tts.service`): Kokoro-82M base prosody synthesis at 24 kHz.
- **Hop 2** (`z170n:8890`, `raphael-rvc.service`): RVC v2 neural voice conversion using `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs on 68 verified clips).

The GPT-SoVITS backend at port `9880` is the component this optimizer directly manages and tunes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| **STT** | Speech-to-Text | Used in evaluation to transcribe synthesized audio back to text for word-accuracy scoring |
| **RVC** | Retrieval-based Voice Conversion | The neural voice conversion model (Hop 2) that gives Raphael his distinctive timbre |
| **IVF** | Inverted File Index | The index structure used by the RVC model (`IVF298`) for efficient voice similarity retrieval |
| **WAV** | Waveform Audio File | The audio container format used throughout training and evaluation |
| **JSONL** | JSON Lines | Append-only log format for `history.jsonl` — one JSON object per line, ideal for streaming/append workloads |
| **API** | Application Programming Interface | The HTTP endpoint at `127.0.0.1:9880` the optimizer calls to synthesize audio |
| **GPU** | Graphics Processing Unit | Required for RVC inference and GPT-SoVITS training (CUDA-accelerated) |
| **VRAM** | Video RAM | GPU memory — the RVC service co-resides with llama-server at ~10.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:45 PM EST.*
