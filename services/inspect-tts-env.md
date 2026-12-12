# TTS Environment Inspector

## Overview

The TTS environment is a multi-node voice synthesis stack spanning two machines: **worker-01** (a Raspberry Pi 4) and **orin-nano** (an NVIDIA Jetson Orin Nano). It delivers a custom voice called **"Great Sage"** through two independent engines — a lightweight ONNX-based Piper server on the Pi 4 and a heavier GPT-SoVITS v2 pipeline on the Orin Nano — orchestrated entirely through Ansible playbooks and a nightly Python training loop.

---

## 1. What Is Installed and Configured

| Component | Host | Path / Location |
|---|---|---|
| Piper TTS server (custom DSP) | `worker-01` | `/opt/piper/server.py` |
| Piper voice model | `worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` (+ `.json`) |
| GPT-SoVITS repo & venv | `orin-nano` | `/opt/gpt-sovits/repo`, `/opt/gpt-sovits/venv` |
| Raphael TTS dataset & curation venv | `orin-nano` | `/opt/raphael-tts-dataset/` |
| Training WAVs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights & backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/` |
| Nightly eval outputs & state | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval/` |
| TTS adapter (FastAPI sidecar) | `orin-nano` | `tts_adapter_server.py` |
| Dataset curation scripts | `orin-nano` | `curate_refs.py`, `filter_pure_sage.py` |

---

## 2. What Each Service Does

### Piper TTS Server (`server.py` on worker-01)

A self-contained Python HTTP server providing text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies a custom **Raphael DSP** post-processing chain:
  - **+4% pitch lift** for a youthful, crystalline tone (resampling at 1.04× rate).
  - **11 ms harmonic shimmer** at 18% wet mix — a subtle echo delay that adds a "Voice of the World" resonance.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp delivery), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

### GPT-SoVITS v2 Engine (`orin-nano`, port 9880)

The heavy-weight neural TTS backend running on the Orin Nano's GPU. It provides:

- **Zero-shot voice cloning** from a reference audio clip + its transcript.
- Hot-swappable **GPT weights** (text-to-token model) and **SoVITS weights** (token-to-waveform vocoder) via `/set_gpt_weights` and `/set_sovits_weights` endpoints.
- Streaming WAV output for low-latency playback.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of GPT-SoVITS on port 9880. It:

- Exposes an OpenAI-compatible `/v1/audio/speech` endpoint.
- Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, prompt text, sampling params, speed factor).
- **Auto-syncs weights**: before each synthesis request, it checks whether the profile's GPT/SoVITS weight paths differ from what's currently loaded and hot-swaps them via the backend API.
- Normalizes "Great Sage" cadence — rewrites the character's signature prefixes (e.g., `Notice.` → `Notice,`) for natural prosody.
- Streams audio chunks back to the caller in 4 KB increments.
- References a DSP config at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for additional post-processing.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Data preparation**: Trims and normalizes WAV files (80 Hz highpass, silence removal, 32 kHz mono) via `ffmpeg`.
- **MFCC profiling**: Extracts 20-dimensional MFCC features (mean + std) from reference clips using `librosa` for similarity scoring.
- **Model evaluation**: Synthesizes three benchmark prompts, compares output MFCC profiles against verified reference clips, and scores quality.
- **Weight promotion**: Backs up current weights to `backup_prev/`, promotes new weights if the eval score improves, and updates `state.json` / `history.jsonl` for tracking.
- Uses a curated set of **verified clips** (8 known-good Sage lines) as ground truth.

### Dataset Curation Scripts (`curate_refs.py`, `filter_pure_sage.py`)

Utility scripts on orin-nano for filtering and preparing the training dataset — isolating clean "Great Sage" audio segments from raw recordings.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS variant, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to control node for review |

### Service Wiring & Data Flow

- **worker-01** runs the Piper server as a standalone Python process (deployed via `deploy_tts.yml` using `raw` module with privilege escalation through `doas` or `sudo`).
- **orin-nano** runs GPT-SoVITS on **port 9880** (localhost only). The TTS adapter sidecar proxies requests to it, adding weight management and cadence normalization.
- The `raphael-tts` **systemd unit** on orin-nano manages the adapter process lifecycle.
- The nightly trainer runs independently, writing eval results to `/opt/raphael-tts-dataset/nightly_eval/` and promoting weights that land in `/opt/gpt-sovits/custom_weights/`.
- Infrastructure drift detection (`_infra_sync.py`, `live_util_probe.py`) probes open ports and checks systemd/Docker service states to detect configuration drift between defined and actual states.

### Key Ports

- **worker-01**: Piper server (port determined by `server.py` config, typically 5000-range).
- **orin-nano**: GPT-SoVITS backend on `127.0.0.1:9880`; TTS adapter sidecar on its own port (FastAPI default or configured).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio in the Great Sage voice |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference on the Pi 4 |
| **DSP** | Digital Signal Processing | The post-processing chain (pitch lift, shimmer) that gives Sage its distinctive character |
| **IPA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:54 PM EST.*
