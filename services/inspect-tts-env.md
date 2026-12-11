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
  - **11 ms harmonic shimmer** (18% wet mix) emulating a "Voice of the World" resonance.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the **`deploy_tts.yml`** Ansible playbook, which SSHes into `worker-01`, writes the server script, and restarts the service.

### GPT-SoVITS v2 Engine (`orin-nano`)

The heavy-weight neural TTS backend running on the Jetson Orin Nano's GPU. It listens on **port 9880** (localhost) and provides:

- **`/set_gpt_weights`** and **`/set_sovits_weights`** endpoints for hot-swapping model checkpoints.
- **`/tts`** endpoint accepting text, reference audio, and generation parameters (top_k, top_p, temperature).
- Streaming chunked audio responses.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application that acts as a unified, OpenAI-compatible speech endpoint. It:

- Exposes **`POST /v1/audio/speech`** and **`GET /health`**.
- Normalizes "Great Sage" cadence (e.g., converts `"Notice. <text>"` → `"Notice, <text>"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`, falling back to defaults (reference clip `sage_0026_trim.wav`, temperature 0.55, speed 1.06×).
- Hot-syncs GPT and SoVITS weights to the backend when the profile changes.
- Streams audio chunks from the GPT-SoVITS backend (port 9880) back to the caller.
- Applies optional DSP from `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

### Nightly Training Loop (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs nightly to fine-tune the Great Sage voice:

- **Prepares training WAVs**: trims silence, applies highpass filtering, resamples to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** (20 coefficients, mean + std) from verified reference clips using `librosa`.
- **Evaluates** the current model against three benchmark prompts, comparing generated audio to reference MFCC profiles.
- **Manages state** in `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends history to `history.jsonl`.
- **Backs up** previous weights to `/opt/gpt-sovits/custom_weights/backup_prev/` before promoting new ones.
- Uses a curated set of **8 verified clips** (IDs 0008–0161) as ground-truth references.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — Python scripts on `orin-nano` under `/opt/raphael-tts-dataset/` for filtering and preparing training data. Retrieved for inspection via the **`inspect-tts-env.yml`** Ansible playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/` |

### Data Flow

1. **Speech requests** hit the TTS adapter on `orin-nano` at `/v1/audio/speech`.
2. The adapter normalizes text, syncs weights if needed, then forwards to the **GPT-SoVITS backend** at `127.0.0.1:9880`.
3. Audio chunks stream back through the adapter to the caller.
4. For lightweight/low-latency use, **Piper on `worker-01`** serves as an independent fallback engine.
5. **Nightly**, the trainer script evaluates model quality, retrains on curated clips, and promotes improved weights — which the adapter picks up automatically on the next request via `best_voice_profile.json`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:13 PM EST.*
