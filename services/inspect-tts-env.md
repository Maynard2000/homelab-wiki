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
  - **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo effect.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Returns raw PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the `deploy_tts.yml` Ansible playbook, which pushes the full `server.py` script to `/opt/piper/` and restarts the service.

### GPT-SoVITS v2 Engine (`orin-nano`, port 9880)

The heavyweight neural TTS backend running on the Orin Nano's GPU. It provides:

- **Zero-shot voice cloning** from a reference audio clip plus its transcript.
- **Streaming synthesis** — returns audio in chunks for low-latency playback.
- **Hot-swappable weights** via `set_gpt_weights` and `set_sovits_weights` API endpoints, allowing the nightly trainer to promote new checkpoints without restarting the server.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend and adds:

- **Voice profile management** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for the current best weights, reference audio, and generation parameters (top_k, top_p, temperature, speed).
- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for more natural prosody.
- **Automatic weight syncing** — before each synthesis request, checks whether the backend has the latest GPT and SoVITS weights and hot-loads them if changed.
- **Streaming passthrough** — chunks the backend's response (4 KB at a time) for real-time playback.
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

1. **Prepares training data** — trims and normalizes WAV files (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM).
2. **Trains** GPT-SoVITS on the curated dataset in `/opt/raphael-tts-dataset/train_sage/`.
3. **Evaluates** the new model against benchmark prompts using **MFCC** (Mel-frequency cepstral coefficients) similarity scoring against verified reference clips.
4. **Promotes or rolls back** — if the new model scores better, it copies weights to `/opt/gpt-sovits/custom_weights/` and backs up the previous best. State is tracked in `state.json` and `history.jsonl`.

### Dataset Curation Scripts (`curate_refs.py`, `filter_pure_sage.py`)

Utility scripts fetched via the `inspect-tts-env.yml` playbook for reviewing and filtering the training dataset — ensuring only clean, verified "Great Sage" audio clips are used for training.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Pushes `server.py` + restarts Piper |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys/restarts `raphael-tts` systemd service |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

### Data Flow

1. **Text input** arrives at the TTS adapter (`tts_adapter_server.py`) on orin-nano.
2. The adapter normalizes cadence, syncs weights if needed, and forwards the request to the **GPT-SoVITS backend** on `127.0.0.1:9880`.
3. The backend streams audio chunks back through the adapter to the caller.
4. For lightweight/low-latency use cases, **worker-01's Piper server** handles synthesis independently using the ONNX model.
5. **Nightly**, the trainer retrains on new data, evaluates against MFCC benchmarks, and promotes the best weights — the adapter picks them up automatically on the next request.

### Key Ports

- **9880** — GPT-SoVITS inference API (orin-nano, localhost)
- **Piper server** — HTTP on worker-01 (standard port, systemd-managed)

### Systemd Units

- `raphael-tts` — manages the TTS adapter/service on orin-nano, restarted by `deploy-orin-kokoro.yml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into the Great Sage voice |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference on the Pi 4 |
| **DSP** | Digital Signal Processing | The custom post-processing (pitch lift, shimmer) that gives Sage its character |
| **IPA** | International Phonetic Alphabet | Intermediate representation between text and phoneme IDs in Piper |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio feature vectors used to score similarity between generated and reference clips |
| **PCM** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:46 PM EST.*
