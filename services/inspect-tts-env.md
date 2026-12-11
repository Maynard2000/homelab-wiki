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
  - **+4% pitch lift** for a youthful/crystalline tone.
  - **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for liveness checks.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

A heavier neural TTS engine running on the Orin Nano's GPU. The stack includes:

- **GPT-SoVITS repo** at `/opt/gpt-sovits/repo` with a dedicated Python venv.
- **Custom weights** stored in `/opt/gpt-sovits/custom_weights/`, with previous-generation backups in `backup_prev/`.
- A **voice profile** (`best_voice_profile.json`) controlling GPT weights, SoVITS weights, reference audio, and generation parameters (top_k, top_p, temperature, speed).

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a reverse-proxy and normalization layer in front of the GPT-SoVITS backend (listening on `127.0.0.1:9880`). It:

- Exposes an OpenAI-compatible `/v1/audio/speech` endpoint.
- **Normalizes "Great Sage" cadence** — rewrites the character's signature prefixes (Notice, Answer, Confirmed, etc.) to use commas instead of periods for natural speech flow.
- **Hot-syncs weights**: before each synthesis, it checks whether the voice profile's GPT or SoVITS weight paths have changed and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints if so.
- Streams audio chunks back to the caller for low-latency playback.
- Loads DSP parameters from `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.
- Provides a `/health` endpoint reporting engine, voice, active weights, and reference audio.

### Nightly Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Prepares WAVs**: trims silence, applies highpass filtering (80 Hz), resamples to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** using `librosa` for voice similarity scoring.
- **Evaluates** the current model against three benchmark prompts, comparing output MFCCs to verified reference clips.
- **Manages state** in `state.json` and appends results to `history.jsonl` for trend tracking.
- **Backs up weights** before promoting new ones.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** on `orin-nano` filter and prepare training audio clips. These are fetched to the control node via the `inspect-tts-env.yml` playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys adapter, restarts `raphael-tts` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

### Data Flow

1. **Piper path (worker-01):** Text → espeak-ng IPA → ONNX inference → Raphael DSP → WAV response.
2. **GPT-SoVITS path (orin-nano):** Text → cadence normalization → weight sync → backend inference on port 9880 → streamed WAV.
3. **Nightly loop (orin-nano):** Trim WAVs → train → evaluate via MFCC → promote/backup weights → update `best_voice_profile.json`.

### Ports & Services

- **worker-01**: Piper server (custom port, HTTP).
- **orin-nano**: GPT-SoVITS backend on `127.0.0.1:9880`; TTS adapter sidecar (FastAPI, external-facing).
- **systemd unit**: `raphael-tts` on orin-nano manages the adapter process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core purpose of this entire stack — converting text to the Great Sage voice. |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU-efficient inference on the Pi 4. |
| **DSP** | Digital Signal Processing | The custom pitch-lift and shimmer effects that give Great Sage its signature sound. |
| **IPA** | International Phonetic Alphabet | Intermediate representation espeak-ng produces before phoneme ID mapping. |
| **PCM** | Pulse-Code Modulation | Raw audio format (16-bit signed integers) before WAV encapsulation. |
| **WAV** | Waveform Audio File Format | Container format for TTS output, with RIFF header. |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Feature vectors used to score voice similarity during nightly evaluation. |
| **API** | Application Programming

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:16 PM EST.*
