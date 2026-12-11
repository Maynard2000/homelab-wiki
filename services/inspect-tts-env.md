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
  - **11 ms harmonic shimmer** (echo at 18% wet mix) for a subtle "Voice of the World" quality.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV over HTTP. Deployed via `deploy_tts.yml` Ansible playbook.

### GPT-SoVITS v2 Backend (`orin-nano`, port 9880)

The heavier synthesis engine running on the Orin Nano's GPU. It accepts requests with reference audio, prompt text, and generation parameters (`top_k`, `top_p`, `temperature`). The nightly trainer evaluates and retrains models against this backend.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy layer sitting in front of GPT-SoVITS. It:

- Exposes an OpenAI-compatible `/v1/audio/speech` endpoint.
- Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (defaults to reference clip `sage_0026_trim.wav`).
- **Hot-swaps weights** at runtime by calling GPT-SoVITS's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes.
- Applies **cadence normalization** (e.g., `"Notice."` → `"Notice,"`) to match Great Sage's speech patterns.
- Streams audio chunks back to the caller for low-latency playback.
- References a DSP config at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

### Nightly Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training/evaluation loop:

- **Prepares WAVs**: trims silence, applies highpass filtering, resamples to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** using `librosa` for speaker similarity scoring.
- **Evaluates** the current model against three benchmark prompts, comparing output MFCCs to verified reference clips.
- **Promotes or rolls back** weights in `/opt/gpt-sovits/custom_weights/` based on quality scores, maintaining backups in `backup_prev/`.
- Tracks state in `nightly_eval/state.json` and history in `nightly_eval/history.jsonl`.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — used to select and clean reference audio clips for training. Fetched to the control node via the `inspect-tts-env.yml` playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys TTS adapter, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

### Data Flow

1. **Text input** arrives at the TTS adapter (`orin-nano`) via `/v1/audio/speech`.
2. Adapter normalizes cadence, syncs weights if changed, then forwards to **GPT-SoVITS** on `127.0.0.1:9880`.
3. GPT-SoVITS generates audio using the reference clip + current weights; adapter streams WAV back.
4. For lightweight/low-latency use, **Piper** on `worker-01` handles synthesis independently.
5. **Nightly trainer** evaluates quality, promotes better weights, and updates the voice profile — the adapter picks up changes on the next request.

### Key Ports

- **Piper server** (`worker-01`): HTTP (default Python `ThreadingHTTPServer` port).
- **GPT-SoVITS** (`orin-nano`): `9880` (internal, localhost only).
- **TTS Adapter** (`orin-nano`): FastAPI default `8000` (or configured port), exposed as the public-facing endpoint.

### Systemd Units

- `raphael-tts` on `orin-nano` — manages the TTS adapter sidecar process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference |
| **DSP** | Digital Signal Processing | The custom pitch/shimmer effects that give Great Sage its character |
| **IPA** | International Phonetic Alphabet | Intermediate representation for phoneme mapping in Piper |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Feature vector used to score speaker similarity during nightly eval |
| **PCM** | Pulse-Code Modulation | Raw audio format (16-bit samples) output by both engines |
| **WAV** | Waveform Audio File Format | Container format for audio output |
| **API** | Application Programming Interface | The HTTP endpoints clients call to request speech |
| **GPU** | Graphics Processing Unit | Accelerates GPT-So

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:27 AM EST.*
