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
- Applies **cadence normalization** — rewriting Sage-style sentence openers ("Notice.", "Answer.", "Confirmed.") into comma-separated form for natural prosody.
- **Syncs weights** to the GPT-SoVITS backend via its `set_gpt_weights` and `set_sovits_weights` API endpoints before each synthesis call.
- Streams audio chunks back from the backend (4096-byte chunks) for low-latency delivery.
- Defaults: `top_k=5`, `top_p=0.85`, `temperature=0.55`, `speed_factor=1.06`.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python training loop that incrementally fine-tunes the GPT-SoVITS v2 model on curated "Great Sage" audio clips. It:

- Maintains a **state file** (`state.json`) tracking `s2_epochs`, `s1_epochs`, and `best_score` across runs.
- Progressively increases training: S2 epochs by +4 (capped at 16), S1 epochs by +4 (capped at 24).
- Runs the full GPT-SoVITS data preparation pipeline: `1-get-text.py` → `2-get-hubert-wav32k.py` → `3-get-semantic.py`.
- **Evaluates** each checkpoint by synthesizing benchmark prompts, extracting MFCC profiles from reference clips, and scoring similarity.
- Promotes weights to `custom_weights/` only when a new best score is achieved; backs up previous weights to `backup_prev/`.
- Uses a curated set of **8 verified clips** (IDs 0008–0161) with known ground-truth text.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts on orin-nano used to filter and prepare reference audio clips for training. Retrieved to the control node via the `inspect-tts-env.yml` playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | pi4-worker-01 | Writes `server.py` to `/opt/piper/`, restarts the `raphael-tts` service via `rc-service`, then polls `/health` on port 8880 until ready |
| `deploy-orin-kokoro.yml` | orin-nano | Deploys Kokoro TTS, verifies health endpoint on a configurable `tts_port` with retries |
| `inspect-tts-env.yml` | orin-nano | Fetches curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node |

### Port Map

| Service | Port | Protocol | Host |
|---|---|---|---|
| Piper TTS server | 8880 | HTTP | pi4-worker-01 |
| GPT-SoVITS backend | 9880 | HTTP | orin-nano |
| TTS adapter (FastAPI) | configurable | HTTP | orin-nano |
| Kokoro TTS | configurable (`tts_port`) | HTTP | orin-nano |

### Data Flow

```
Client Request
       │
       ▼
┌─────────────────────┐     ┌──────────────────────────┐
│  Piper (pi4-worker) │     │ TTS Adapter (orin-nano)  │
│  :8880              │     │ /v1/audio/speech         │
│  ONNX inference     │     │         │                │
│  + Raphael DSP      │     │         ▼                │
└─────────────────────┘     │  GPT-SoVITS v2 :9880     │
                            │  (streaming chunks)      │
                            └──────────────────────────┘
                                       ▲
                                       │ weight sync
                            ┌──────────────────────────┐
                            │  Nightly Trainer         │
                            │  train_sage/ → weights/  │
                            │  eval → state.json       │
                            └──────────────────────────┘
```

### Service Management

- **pi4-worker-01**: The Piper server runs under **OpenRC** (`rc-service raphael-tts restart`). The deploy playbook writes the server script, restarts the service, and polls health with a 6-iteration retry loop.
- **orin-nano**: The GPT-SoVITS backend and adapter run as services. The nightly trainer is invoked as a standalone script using the GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`) with `PYTHONPATH` set to include both the repo root and the GSV subdirectory. All subprocess calls use `check=True` for fail-fast behavior.

### Key Design Decisions

- **Dual-engine redundancy**: Piper provides fast, low-resource synthesis on the Pi; GPT-SoVITS provides higher-fidelity voice cloning on the Orin Nano.
- **Incremental training with rollback**: The nightly trainer only promotes weights on improvement, maintaining backups in `backup_prev/`.
- **Voice profile hot-swap**: The adapter reads `best_voice_profile.json` at request time, so weight promotions take effect without restarting the adapter.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:18 PM EST.*
