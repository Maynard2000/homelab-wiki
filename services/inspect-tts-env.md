# TTS Environment Inspector

## Overview

The TTS environment is a multi-node voice synthesis stack spanning two machines: **pi4-worker-01** (a Raspberry Pi 4) and **orin-nano** (an NVIDIA Jetson Orin Nano). It delivers a custom voice called **"Great Sage"** through two independent engines — a lightweight ONNX-based Piper server on the Pi 4 and a heavier GPT-SoVITS v2 pipeline on the Orin Nano — orchestrated entirely through Ansible playbooks and a nightly Python training loop.

---

## 1. What Is Installed and Configured

| Component | Host | Path / Location |
|---|---|---|
| Piper TTS server (custom DSP) | pi4-worker-01 | `/opt/piper/server.py` |
| Piper voice model | pi4-worker-01 | `/opt/piper/voices/en_US-amy-medium.onnx` (+ `.json` config) |
| GPT-SoVITS repo & venv | orin-nano | `/opt/gpt-sovits/repo`, `/opt/gpt-sovits/venv` |
| Raphael TTS dataset & curation venv | orin-nano | `/opt/raphael-tts-dataset/` |
| Training WAVs & logs | orin-nano | `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights & backups | orin-nano | `/opt/gpt-sovits/custom_weights/` |
| Nightly eval outputs & state | orin-nano | `/opt/raphael-tts-dataset/nightly_eval/` |
| TTS adapter (FastAPI sidecar) | orin-nano | `tts_adapter_server.py` |
| Kokoro TTS deployment | orin-nano | Deployed via `deploy-orin-kokoro.yml` |
| Dataset curation scripts | orin-nano | `curate_refs.py`, `filter_pure_sage.py` |

---

## 2. What Each Service Does

### Piper TTS Server (`server.py` on pi4-worker-01)

A self-contained Python HTTP server that provides text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies a custom **Raphael DSP** post-processing pass: a +4% pitch lift for a "youthful/crystalline tone" and an 11 ms harmonic shimmer at 18% wet mix.
- Inference scales are tuned for a deadpan, crisp delivery: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.
- Serves WAV audio over HTTP on **port 8880** with a `/health` endpoint.

### GPT-SoVITS Adapter Server (`tts_adapter_server.py` on orin-nano)

A **FastAPI** sidecar that fronts the GPT-SoVITS v2 backend. It:

- Exposes `/v1/audio/speech` (POST) and `/health` (GET).
- Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (or falls back to defaults referencing `sage_0026_trim.wav`).
- **Syncs weights** to the GPT-SoVITS backend via its `set_gpt_weights` / `set_sovits_weights` API endpoints before each synthesis.
- Normalizes "Sage cadence" in input text (e.g., converting `"Notice. "` → `"Notice, "`).
- Streams audio chunks from the backend (port **9880**) back to the caller.
- Defaults: `top_k=5`, `top_p=0.85`, `temperature=0.55`, `speed_factor=1.06`.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a **nightly training and evaluation loop** for the Great Sage voice. It:

- **Prepares datasets** by running GPT-SoVITS's three-stage pipeline: `1-get-text.py` → `2-get-hubert-wav32k.py` → `3-get-semantic.py`.
- **Trains incrementally**: S2 model epochs increase by 4 per night (capped at 16), S1 by 4 (capped at 24), tracked in `state.json`.
- **Evaluates** the model against benchmark prompts using MFCC profile comparison (`librosa`) and similarity scoring against verified reference clips.
- **Backs up** weights to `backup_prev/` before overwriting, maintaining a rolling best-score record.
- Uses a dedicated dataset venv at `/opt/raphael-tts-dataset/venv/bin/python3` for data scripts and `/opt/gpt-sovits/venv/bin/python3` for model scripts.

### Dataset Curation Scripts

Two scripts (`curate_refs.py`, `filter_pure_sage.py`) live on the Orin Nano and are **fetched to the control node** via the `inspect-tts-env.yml` playbook for review. These handle selecting and filtering reference audio clips for training.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py` to `/opt/piper/`, restarts the `raphael-tts` service via `rc-service`, and polls `/health` on port 8880 until it returns 200. |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS and verifies health at `http://localhost:{tts_port}/health` with 5 retries. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node for inspection. |

### Port Map

| Port | Service | Host |
|---|---|---|
| **8880** | Piper TTS HTTP server | pi4-worker-01 |
| **9880** | GPT-SoVITS v2 backend API | orin-nano |
| *(configurable)* | Kokoro TTS | orin-nano |

### Data Flow

```
User Request
    │
    ▼
tts_adapter_server.py (FastAPI, orin-nano)
    │  normalizes text, syncs weights
    ▼
GPT-SoVITS v2 backend (port 9880, orin-nano)
    │  streams audio chunks
    ▼
Adapter returns WAV to caller

─── OR ───

User Request
    │
    ▼
Piper server.py (port 8880, pi4-worker-01)
    │  espeak-ng → ONNX inference → Raphael DSP
    ▼
WAV response
```

### Nightly Training Loop

The trainer runs on a schedule, incrementally training on curated WAVs in `/opt/raphael-tts-dataset/train_sage/wavs/`. After each training cycle it evaluates against benchmark prompts, compares MFCC embeddings to reference clips, and promotes the best-scoring weights to `custom_weights/`. The adapter server picks up new weights on the next request via the voice profile JSON.

### Service Management

The Piper server on the Pi 4 is managed as an **OpenRC service** (`rc-service raphael-tts restart`), consistent with Alpine Linux or a similar minimal distro. The Orin Nano services (GPT-SoVITS, adapter) are managed through their respective process managers, with the Ansible deploy playbooks handling health verification post-deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:09 PM EST.*
