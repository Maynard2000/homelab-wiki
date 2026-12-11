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
  - **+4% pitch lift** for a youthful, crystalline tone.
  - **11 ms harmonic shimmer** (18% wet mix) — a subtle echo effect that adds character.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp delivery), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV at the model's native sample rate.
- Exposes a `/health` endpoint for liveness checks.

### GPT-SoVITS v2 Engine (`orin-nano`)

The heavyweight synthesis backend running on the Orin Nano's GPU. It listens on **port 9880** and provides:

- **Zero-shot voice cloning** from a reference audio clip + its transcript.
- Configurable generation parameters (`top_k`, `top_p`, `temperature`).
- Hot-swappable GPT and SoVITS weight files via `set_gpt_weights` / `set_sovits_weights` API endpoints.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application that sits in front of the GPT-SoVITS backend and provides a clean, OpenAI-compatible `/v1/audio/speech` endpoint. It:

- Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (defaults to clip `sage_0026_trim.wav`).
- **Normalizes Sage cadence** — rewrites Great Sage's signature prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for more natural prosody.
- **Hot-syncs weights** — before each synthesis request, checks whether the profile's GPT/SoVITS weight paths have changed and calls the backend's weight-swap endpoints if so.
- **Streams audio** back in 4 KB chunks for low-latency playback.
- Applies a **speed factor** (default 1.06×) and references a DSP config at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.
- Exposes `/health` returning node name, engine version, active voice, and current weight filenames.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Prepares training WAVs** — trims silence, applies an 80 Hz high-pass filter, resamples to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** from reference clips using `librosa` for quality comparison.
- **Evaluates the model** by synthesizing three benchmark prompts and comparing output MFCCs against verified reference clips (eight curated "Great Sage" lines).
- **Manages weight promotion** — copies new best weights to `/opt/gpt-sovits/custom_weights/` and backs up the previous best to `backup_prev/`.
- Tracks state in `state.json` and appends to `history.jsonl` for longitudinal quality tracking.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** — selects and prepares reference audio clips for training.
- **`filter_pure_sage.py`** — filters the dataset to include only clips with verified Great Sage voice characteristics.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to control node |

### Data Flow

1. **Text input** arrives at either the Piper server (worker-01) or the TTS adapter (orin-nano, port 9880 backend).
2. The adapter normalizes cadence, syncs weights if changed, then POSTs to GPT-SoVITS on `127.0.0.1:9880`.
3. GPT-SoVITS synthesizes audio using the reference clip and current weights.
4. The adapter streams WAV chunks back to the caller.
5. On worker-01, Piper runs entirely self-contained — text → espeak-ng IPA → ONNX inference → DSP → WAV.

### Ports & Endpoints

- **worker-01**: Piper HTTP server (port configured in `server.py`, serves `/health` and synthesis).
- **orin-nano**: GPT-SoVITS backend on `127.0.0.1:9880`; TTS adapter exposes `/v1/audio/speech` and `/health`.

### Systemd & Privilege Escalation

- `deploy_tts.yml` uses `doas` or `sudo` to write files as root on worker-01.
- `deploy-orin-kokoro.yml` restarts the `raphael-tts` systemd service on orin-nano.
- The nightly trainer runs under the GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`) with dataset tools from a separate venv (`/opt/raphael-tts-dataset/venv/bin/python3`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:58 AM EST.*
