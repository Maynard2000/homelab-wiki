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
  - **11 ms harmonic shimmer** at 18% wet mix (a subtle echo delay mimicking a "Voice of the World" resonance).
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV with a hand-built RIFF header.
- Exposes a `/health` endpoint for liveness checks.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

A heavier, higher-quality voice engine running on the Orin Nano's GPU. The GPT-SoVITS backend listens on **port 9880** and provides:

- **Zero-shot voice cloning** from a reference audio clip (the "Great Sage" reference is `sage_0026_trim.wav`).
- Configurable generation parameters: `top_k`, `top_p`, `temperature`, and `speed_factor`.
- Hot-swappable GPT and SoVITS weight files via `set_gpt_weights` / `set_sovits_weights` API endpoints.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a reverse-proxy and normalization layer in front of GPT-SoVITS:

- **`POST /v1/audio/speech`** — accepts text, normalizes "Great Sage" cadence (e.g., converting `"Notice."` → `"Notice,"`), syncs backend weights if changed, then streams audio chunks from GPT-SoVITS back to the caller.
- **`GET /health`** — reports current engine, voice profile, and loaded weight filenames.
- Loads a persistent voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`, falling back to hardcoded defaults.
- References a DSP config at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Data preparation**: trims and normalizes WAV files (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM) via `ffmpeg`.
- **MFCC profiling**: extracts 20-dimensional MFCC features (mean + std) using `librosa` for voice similarity scoring.
- **Model evaluation**: synthesizes benchmark prompts through the GPT-SoVITS API on `127.0.0.1:9880`, compares output MFCC profiles against verified reference clips, and writes results to `nightly_eval/state.json` and `history.jsonl`.
- **Weight promotion**: backs up previous weights to `backup_prev/` and promotes new best weights when evaluation scores improve.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts for filtering and selecting "pure Sage" voice clips from raw recordings. Fetched to the control node via the `inspect-tts-env.yml` playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys TTS adapter, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Data Flow

1. **Text input** arrives at the TTS adapter (`orin-nano`, FastAPI) or directly at the Piper server (`worker-01`).
2. The adapter normalizes cadence, syncs weights if needed, and forwards to GPT-SoVITS on **localhost:9880**.
3. GPT-SoVITS generates audio; the adapter streams WAV chunks back.
4. On `worker-01`, Piper handles inference locally with ONNX — no network dependency on the Orin Nano.
5. The nightly trainer evaluates model quality, compares MFCC vectors, and promotes improved weights automatically.

### Infrastructure Drift Detection

The `_infra_sync.py` tool probes open ports on each node, detects running services and loaded models, and compares them against defined roles in the infra YAML. Any mismatch is flagged as **drift: present**, ensuring the live environment matches the declared configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio in the "Great Sage" voice. |
| **ONNX** | Open Neural Network Exchange | An open format for ML models; Piper uses ONNX for fast CPU inference on the Pi 4. |
| **DSP** | Digital Signal Processing | Post-processing (pitch shift, echo/shimmer) applied to raw TTS output to shape the character's unique sound. |
| **IPA** | International Phonetic Alphabet | espeak-ng outputs IPA phonemes, which the Piper model consumes as input tokens. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; all WAV output is 16-bit PCM. |
| **WAV** | Waveform Audio File Format | Container format for audio output, with a RIFF header wrapping PCM data. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:30 AM EST.*
