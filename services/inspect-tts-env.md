# TTS Environment Inspector

## Overview

The TTS environment is a multi-node voice synthesis stack spanning two machines: **pi4-worker-01** (a Raspberry Pi 4) and **orin-nano** (an NVIDIA Jetson Orin Nano). It delivers a custom voice called **"Great Sage"** through two independent engines — a lightweight ONNX-based Piper server on the Pi 4 and a heavier GPT-SoVITS v2 pipeline on the Orin Nano — orchestrated entirely through Ansible playbooks and a nightly Python training loop.

---

## 1. What Is Installed and Configured

| Component | Host | Path / Location |
|---|---|---|
| Piper TTS server (custom DSP) | `pi4-worker-01` | `/opt/piper/server.py` |
| Piper voice model | `pi4-worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` (+ `.json`) |
| GPT-SoVITS repo & venv | `orin-nano` | `/opt/gpt-sovits/repo`, `/opt/gpt-sovits/venv` |
| Raphael TTS dataset & curation venv | `orin-nano` | `/opt/raphael-tts-dataset/` |
| Training WAVs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights & backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/` |
| Nightly eval outputs & state | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval/` |
| TTS adapter (FastAPI sidecar) | `orin-nano` | `tts_adapter_server.py` |
| Kokoro TTS deployment | `orin-nano` | Deployed via `deploy-orin-kokoro.yml` |
| Dataset curation scripts | `orin-nano` | `curate_refs.py`, `filter_pure_sage.py` |

---

## 2. What Each Service Does

### Piper TTS Server (`server.py` on pi4-worker-01)

A self-contained Python HTTP server providing text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies custom **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer (18% wet mix) for the "Voice of the World" effect.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Exposes `/health` for liveness checks and returns WAV audio on synthesis requests.

Deployed via the **`deploy_tts.yml`** Ansible playbook, which writes the server script directly to `/opt/piper/server.py` and restarts the service.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

The heavy-weight engine running on the Jetson Orin Nano. Components:

- **GPT-SoVITS backend** on port **9880** — handles model inference with reference-audio-driven voice cloning.
- **TTS Adapter** (`tts_adapter_server.py`) — a FastAPI sidecar that:
  - Normalizes "Great Sage" cadence (e.g., rewrites `"Notice."` → `"Notice,"`).
  - Loads voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`.
  - Syncs GPT and SoVITS weights to the backend via `set_gpt_weights` / `set_sovits_weights` endpoints.
  - Streams audio chunks back from the backend for low-latency delivery.
  - Exposes `/health` and `/v1/audio/speech` endpoints.
  - Default reference audio: `sage_0026_trim.wav` ("Confirmed, analysis complete. It is a Hippokite herb…").

### Nightly Training Loop (`nightly_tts_trainer.py`)

A Python script on **orin-nano** that runs a nightly evaluation-and-training cycle:

- **Prepares WAVs** via ffmpeg (highpass filter, silence removal, resample to 32 kHz mono).
- **Extracts MFCC profiles** (20 coefficients, mean + std) using librosa for voice similarity scoring.
- **Evaluates** the current model against 8 verified reference clips and 3 benchmark prompts by synthesizing audio and comparing MFCC vectors.
- **Tracks state** in `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends to `history.jsonl`.
- **Promotes weights** to `/opt/gpt-sovits/custom_weights/` with backups in `backup_prev/` when quality improves.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts on orin-nano for filtering and curating training reference audio. Fetched for inspection via the **`inspect-tts-env.yml`** playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper server, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |

### Key Ports and Endpoints

- **Piper server** (`pi4-worker-01`): HTTP server with `/health` endpoint (port set by service config).
- **GPT-SoVITS backend** (`orin-nano`): port **9880** — inference engine.
- **TTS Adapter** (`orin-nano`): FastAPI sidecar proxying to the backend, exposing `/v1/audio/speech` and `/health`.
- **Kokoro TTS** (`orin-nano`): deployed via `deploy-orin-kokoro.yml`, health-checked at `http://localhost:{{ tts_port }}/health`.

### Data Flow

1. **Inference requests** hit the TTS Adapter on orin-nano, which normalizes text, syncs weights, and forwards to the GPT-SoVITS backend on port 9880.
2. **Nightly trainer** synthesizes benchmark prompts, scores them via MFCC comparison, and promotes improved weights.
3. **Piper on pi4-worker-01** runs independently as a lightweight fallback/secondary engine with its own DSP chain.
4. The **`migrate-raphael-voice.yml`** playbook has retired the legacy `raphael-tts` systemd service on pi4-worker-01, consolidating heavy workloads on orin-nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:34 PM EST.*
