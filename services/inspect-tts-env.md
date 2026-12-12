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
- Outputs 16-bit PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the `deploy_tts.yml` Ansible playbook, which writes the full `server.py` in-place and restarts the service.

### GPT-SoVITS v2 Engine (`orin-nano`, port 9880)

The heavy-weight neural TTS backend running on the Orin Nano's GPU. It provides:

- **Zero-shot voice cloning** from a reference audio clip + its transcript.
- **Streaming WAV output** for low-latency playback.
- **Hot-swappable weights** via `set_gpt_weights` and `set_sovits_weights` API endpoints.
- Configurable generation parameters: `top_k`, `top_p`, `temperature`, `speed_factor`.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend and adds:

- **Voice profile management** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for the active reference audio, weights, and generation parameters.
- **Automatic weight syncing** — detects when the profile points to new GPT or SoVITS weight files and calls the backend's weight-loading endpoints before synthesizing.
- **Cadence normalization** — rewrites Great Sage's signature prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for natural prosody.
- **Streaming passthrough** — chunks the backend's WAV response in 4 KB blocks for real-time playback.
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly fine-tuning and evaluation loop:

1. **Prepares training data** — trims and normalizes WAVs (highpass at 80 Hz, silence removal, resample to 32 kHz mono) using `ffmpeg`.
2. **Extracts MFCC profiles** from verified reference clips using `librosa` for quality comparison.
3. **Evaluates the current model** against three benchmark prompts, comparing output MFCC profiles to the reference.
4. **Promotes or rolls back weights** — if the new model scores better, it's saved to `custom_weights/`; the previous best is backed up to `backup_prev/`.
5. **Tracks history** in `state.json` and `history.jsonl` for longitudinal quality tracking.

Uses a curated set of **verified clips** (8 specific WAVs with known transcripts) as ground-truth references.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** — selects and prepares reference audio clips for training.
- **`filter_pure_sage.py`** — filters the dataset to include only clips with clean Great Sage voice characteristics.

Fetched to the control node via the `inspect-tts-env.yml` Ansible playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys TTS adapter, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

### Data Flow

1. **Text input** arrives at the TTS adapter (`orin-nano`) or directly at the Piper server (`worker-01`).
2. The adapter normalizes cadence, syncs weights if needed, then forwards the request to GPT-SoVITS on `127.0.0.1:9880`.
3. GPT-SoVITS generates audio using the reference clip and current weights, streaming WAV chunks back through the adapter.
4. On `worker-01`, the Piper server runs a faster, lighter inference path — no streaming, single-shot WAV response.
5. **Nightly**, the trainer script evaluates model quality, potentially promoting new weights that the adapter will pick up on the next request.

### Key Ports

- **9880** — GPT-SoVITS inference API on `orin-nano` (localhost only, behind the adapter).
- **TTS adapter** — FastAPI sidecar port on `orin-nano` (exposed to the homelab).
- **Piper server** — HTTP port on `worker-01` (exposed to the homelab).

### Systemd Units

- **`raphael-tts`** on `orin-nano` — manages the TTS adapter sidecar process; restarted by `deploy-orin-kokoro.yml`.
- Piper service on `worker-01` — restarted by `deploy_tts.yml` after writing the updated server script.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:00 PM EST.*
