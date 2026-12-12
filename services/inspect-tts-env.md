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
- Outputs 16-bit PCM WAV over HTTP.

Deployed via the `deploy_tts.yml` Ansible playbook, which writes the server script directly to `/opt/piper/server.py` and restarts the service.

### GPT-SoVITS v2 Engine (`orin-nano`)

The heavy-weight neural TTS engine running on the Orin Nano's GPU. It listens on **port 9880** and provides:

- Zero-shot voice cloning from a reference audio clip.
- Configurable generation parameters (`top_k`, `top_p`, `temperature`).
- Hot-swappable GPT and SoVITS weight files via `/set_gpt_weights` and `/set_sovits_weights` endpoints.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a smart proxy in front of GPT-SoVITS. It:

- Exposes an OpenAI-compatible `/v1/audio/speech` endpoint.
- Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (defaults to reference clip `sage_0026_trim.wav`).
- **Auto-syncs weights**: before each synthesis, it checks whether the profile's GPT/SoVITS weight paths differ from what's currently loaded and hot-swaps them via the backend API.
- Normalizes "Great Sage" cadence (e.g., converts `"Notice."` → `"Notice,"` for natural phrasing).
- Streams audio chunks back to the caller for low-latency playback.
- References a DSP config at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

### Nightly Training Loop (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly cycle to improve the Great Sage voice:

1. **Prepares training WAVs** — trims silence, applies highpass filtering at 80 Hz, resamples to 32 kHz mono via `ffmpeg`.
2. **Extracts MFCC profiles** from verified reference clips using `librosa` for quality comparison.
3. **Evaluates the current model** against three benchmark prompts, comparing output MFCC similarity to the reference.
4. **Promotes or rolls back weights** based on evaluation scores, storing state in `nightly_eval/state.json` and history in `nightly_eval/history.jsonl`.
5. Maintains a **verified clips manifest** (`VERIFIED_CLIPS`) — eight known-good reference utterances used as ground truth.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** — selects and prepares reference audio clips for training.
- **`filter_pure_sage.py`** — filters the dataset to retain only clean Great Sage utterances.

These are fetched to the control node via the `inspect-tts-env.yml` playbook using `ansible.builtin.fetch`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro-based TTS, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

### Data Flow

1. **Text input** arrives at either the Piper server (worker-01) or the TTS adapter (orin-nano).
2. On **orin-nano**, the adapter normalizes text, syncs weights if needed, then forwards the request to GPT-SoVITS on `127.0.0.1:9880`.
3. Audio is streamed back through the adapter to the caller.
4. **Nightly**, the trainer evaluates model quality and promotes improved weights to `/opt/gpt-sovits/custom_weights/`.

### Key Ports

- **Piper (worker-01)**: HTTP server (default Python `ThreadingHTTPServer` port).
- **GPT-SoVITS (orin-nano)**: `9880` (internal, localhost only).
- **TTS Adapter (orin-nano)**: FastAPI port (exposed externally).

### Systemd Units

- **`raphael-tts`** on orin-nano — managed by `deploy-orin-kokoro.yml`, restarted after deployment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference |
| **DSP** | Digital Signal Processing | The custom post-processing (pitch, shimmer) that gives Great Sage its character |
| **IPA** | International Phonetic Alphabet | Intermediate representation for phoneme mapping in Piper |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Audio feature vectors used to compare voice quality objectively |
| **PCM** | Pulse-Code Modulation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:15 AM EST.*
