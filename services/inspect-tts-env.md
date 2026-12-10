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
| Kokoro TTS deployment | `orin-nano` | Deployed via `deploy-orin-kokoro.yml` |
| Dataset curation scripts | `orin-nano` | `curate_refs.py`, `filter_pure_sage.py` |

---

## 2. What Each Service Does

### Piper TTS Server (`server.py` on worker-01)

A self-contained Python HTTP server providing text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies a custom **Raphael DSP** post-processing chain:
  - **+4% pitch lift** for a youthful, crystalline tone.
  - **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the **`deploy_tts.yml`** Ansible playbook targeting `worker-01`. The playbook sets a fixed system clock (`2026-12-03 01:57:24 UTC`), writes the server script, and restarts the service.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

The heavier, higher-fidelity engine. Components:

- **GPT-SoVITS repo** at `/opt/gpt-sovits/repo` with a dedicated Python venv.
- **TTS Adapter Server** (`tts_adapter_server.py`): A **FastAPI** sidecar that:
  - Proxies requests to the GPT-SoVITS backend at `127.0.0.1:9880`.
  - Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (with sensible defaults).
  - Syncs GPT and SoVITS weights to the backend via `set_gpt_weights` / `set_sovits_weights` endpoints.
  - Normalizes "Great Sage" cadence (e.g., `Notice.` → `Notice,`).
  - Streams audio chunks back to the caller.
  - Exposes `/health` and `/v1/audio/speech` endpoints.
  - Default reference audio: `sage_0026_trim.wav` with prompt text *"Confirmed, analysis complete. It is a Hippokite herb…"*.

### Nightly Training Loop (`nightly_tts_trainer.py`)

A Python script that runs nightly on `orin-nano` to improve voice quality:

- **Prepares WAVs**: Trims silence, applies highpass filtering, resamples to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** using `librosa` for audio fingerprinting.
- **Evaluates** the current model against benchmark prompts by synthesizing audio through the GPT-SoVITS backend (`127.0.0.1:9880`) and comparing MFCC similarity.
- **Manages state** via `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up weights** to `/opt/gpt-sovits/custom_weights/backup_prev/` before promoting new best weights.
- Uses a curated set of **verified clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) as ground-truth references.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes Piper server, sets clock, restarts service |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Data Flow

1. **Text input** arrives at either engine's HTTP endpoint.
2. **worker-01 (Piper)**: text → espeak-ng IPA → ONNX inference → Raphael DSP → WAV response.
3. **orin-nano (GPT-SoVITS)**: text → cadence normalization → weight sync → backend inference at `:9880` → streamed WAV response.
4. **Nightly loop** (orin-nano): synthesizes benchmark prompts → MFCC comparison → promotes or rolls back weights → logs history.

### Lab-Runner Tooling

- **`inspect_docker.py`**: Read-only Docker inspection tool (container state, memory/CPU limits, mounts, logs).
- **`reset_sandbox.py`**: Immutable overlayroot reset with boot timestamp verification, disk space checks, and overlayroot config inspection.
- **`scan_source_directories.py`**: Read-only scan of source roots returning a JSON manifest.

### Key Ports

- **Piper server** (`worker-01`): HTTP (port configured in `server.py`).
- **GPT-SoVITS backend** (`orin-nano`): `127.0.0.1:9880`.
- **TTS Adapter** (`orin-nano`): FastAPI default (configurable via `SOVITS_HOST`/`SOVITS_PORT` env vars).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:22 AM EST.*
