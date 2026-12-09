# TTS Environment Inspector

## Overview

The TTS environment is a multi-node voice synthesis stack spanning two machines: **pi4-worker-01** (a Raspberry Pi 4) and **orin-nano** (an NVIDIA Jetson Orin Nano). It delivers a custom voice called **"Great Sage"** through two independent engines — a lightweight ONNX-based Piper server on the Pi 4 and a heavier GPT-SoVITS v2 pipeline on the Orin Nano — orchestrated entirely through Ansible playbooks and a nightly Python training loop.

---

## 1. What Is Installed and Configured

| Component | Host | Path / Location |
|---|---|---|
| Piper TTS server (custom DSP) | `pi4-worker-01` | `/opt/piper/server.py` |
| Piper voice model | `pi4-worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` (+ `.json`) |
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

### Piper TTS Server (`server.py` on pi4-worker-01)

A self-contained Python HTTP server providing text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies a custom **Raphael DSP** post-processing chain:
  - **+4% pitch lift** for a youthful, crystalline tone.
  - **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for readiness checks.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a streaming proxy in front of the GPT-SoVITS v2 backend (listening on `127.0.0.1:9880`). Key responsibilities:

- **Voice profile management** — loads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` to select GPT/SoVITS weights, reference audio, and inference parameters (`top_k=5`, `top_p=0.85`, `temperature=0.55`, `speed_factor=1.06`).
- **Weight hot-swap** — calls `set_gpt_weights` / `set_sovits_weights` endpoints on the backend when the profile changes, avoiding restarts.
- **Cadence normalization** — rewrites Great Sage's signature prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for natural prosody.
- **Streaming passthrough** — proxies backend audio chunks (4 KB) to the client via `StreamingResponse`.
- **Endpoints**: `GET /health` (status, node, engine, voice, active weights) and `POST /v1/audio/speech` (OpenAI-compatible speech API).

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Data preparation** — trims and normalizes WAVs via `ffmpeg` (highpass 80 Hz, silence removal, resample to 32 kHz mono).
- **MFCC profiling** — extracts 20-bin MFCC vectors (mean + std, L2-normalized) from verified reference clips using `librosa`.
- **Model evaluation** — synthesizes benchmark prompts against the GPT-SoVITS backend, compares output MFCC profiles to references, and scores similarity.
- **Weight promotion** — saves best-performing weights to `/opt/gpt-sovits/custom_weights/` with backups in `backup_prev/`.
- **State tracking** — writes `state.json` and appends to `history.jsonl` in the nightly eval directory.
- Uses a curated set of **8 verified clips** (IDs 0008–0161) as ground-truth references.

### Dataset Curation Scripts (orin-nano)

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts for filtering and preparing training data. Retrieved via the `inspect-tts-env.yml` playbook for auditing.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Service Wiring

- **pi4-worker-01** runs the Piper server as a standalone Python process (deployed via `deploy_tts.yml` using raw SSH commands with `doas`/`sudo`). The legacy `raphael-tts` systemd unit is explicitly stopped and disabled by `migrate-raphael-voice.yml`.
- **orin-nano** runs GPT-SoVITS v2 on port **9880** (localhost only). The FastAPI adapter (`tts_adapter_server.py`) proxies requests to this backend and exposes the OpenAI-compatible `/v1/audio/speech` endpoint. The `raphael-tts` systemd unit on orin-nano is restarted after Kokoro deployments.
- **Data flow**: Client → FastAPI adapter (orin-nano) → GPT-SoVITS backend (`:9880`) → streamed WAV response. The nightly trainer independently calls the same backend for evaluation.
- **Configuration** is centralized in `best_voice_profile.json`, which the adapter reads at request time, enabling weight and parameter changes without restarts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:46 AM EST.*
