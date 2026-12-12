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
  - **11 ms harmonic shimmer** (18% wet mix) — a subtle echo effect giving the voice a distinctive "Voice of the World" character.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp delivery), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV over HTTP.

### GPT-SoVITS v2 Backend (`orin-nano`, port 9880)

The heavy-lift neural TTS engine running on the Orin Nano's GPU. It accepts requests with reference audio clips and text, performing voice-cloned synthesis. The nightly trainer (`nightly_tts_trainer.py`) manages its lifecycle:

- **Training loop**: Prepares curated WAV clips (trimming silence, resampling to 32 kHz mono), extracts **MFCC** profiles for quality scoring, and trains the `raphael_sage` experiment.
- **Evaluation**: Generates benchmark prompts nightly, scores output quality against reference embeddings, and promotes weights to `custom_weights/` only when quality improves.
- **State tracking**: Maintains `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/` for audit and rollback.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a reverse-proxy and normalization layer in front of the GPT-SoVITS backend:

- **Endpoint**: `POST /v1/audio/speech` — accepts text, applies **Sage cadence normalization** (e.g., converting `"Notice."` → `"Notice,"` for natural phrasing), syncs the latest weights to the backend, and streams audio back.
- **Voice profile**: Loads from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`, falling back to defaults (reference clip `sage_0026_trim.wav`, `temperature=0.55`, `speed_factor=1.06`).
- **Weight hot-swap**: Calls `set_gpt_weights` and `set_sovits_weights` on the backend when the profile changes, avoiding restarts.
- **Health**: `GET /health` reports engine status, active weights, and reference clip.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** and **`filter_pure_sage.py`**: Filter and prepare training audio clips, ensuring only clean "Great Sage" utterances enter the training set. Fetched to the control node via `inspect-tts-env.yml` for review.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS variant, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Data Flow

1. **Text input** arrives at either engine's HTTP endpoint.
2. **worker-01 (Piper)**: text → espeak-ng IPA → ONNX inference → Raphael DSP → WAV response.
3. **orin-nano (GPT-SoVITS)**: text → adapter normalizes cadence → backend clones voice from reference clip → streamed WAV chunks returned.
4. **Nightly trainer** runs on `orin-nano`, evaluates new weights against MFCC benchmarks, and promotes only improvements.

### Key Ports & Services

- **Piper server** (`worker-01`): HTTP server on default Python port, managed via systemd.
- **GPT-SoVITS backend** (`orin-nano`): Port **9880** (localhost only).
- **TTS Adapter** (`orin-nano`): FastAPI sidecar, proxies to 9880.
- **Systemd unit** `raphael-tts` (`orin-nano`): Manages the adapter/backend lifecycle.

### Infrastructure Drift Detection

The `_infra_sync.py` tool probes open ports on each node, compares detected services against defined roles, and flags drift. The `live_util_probe.py` script checks container/mount status via SSH for real-time health verification.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Piper to run inference on CPU-only hardware (Pi 4) |
| **DSP** | Digital Signal Processing | The post-processing chain (pitch shift, shimmer) that gives Great Sage its unique character |
| **IPA** | International Phonetic Alphabet | Intermediate representation — espeak-ng converts text to IPA, which maps to model token IDs |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Audio feature vectors used to score synthesis quality objectively |
| **PCM** | Pulse-Code Modulation | Raw audio format (16-bit samples) before WAV container wrapping |
| **WAV** | Waveform Audio File Format | Container format for audio output (RIFF header + PCM data) |
| **API** | Application Programming Interface | The HTTP endpoints (`/v1/audio/speech`, `/health`) that expose TTS to other services |
| **GPU** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:40 AM EST.*
