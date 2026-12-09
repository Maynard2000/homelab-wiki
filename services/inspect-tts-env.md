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
- Applies custom **Raphael DSP**: a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer (18% wet mix) for the "Voice of the World" effect.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the **`deploy_tts.yml`** Ansible playbook, which writes `server.py` directly to `/opt/piper/` and restarts the service.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application acting as a streaming sidecar in front of the GPT-SoVITS v2 backend (listening on `127.0.0.1:9880`). It:

- Normalizes "Great Sage" cadence (e.g., `"Notice."` → `"Notice,"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with sensible defaults (reference audio `sage_0026_trim.wav`, `top_k=5`, `temperature=0.55`, `speed_factor=1.06`).
- Hot-swaps GPT and SoVITS weights on the backend via `set_gpt_weights` / `set_sovits_weights` API calls when the profile changes.
- Streams audio chunks back to the caller from the backend's `/tts_stream` endpoint.
- Exposes `/health` returning engine, voice, and active weight filenames.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Prepares** training WAVs by trimming silence, applying an 80 Hz highpass, and resampling to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from verified reference clips using `librosa`.
- **Evaluates** the current model against three benchmark prompts by synthesizing audio through the GPT-SoVITS backend at `127.0.0.1:9880` and comparing MFCC similarity to references.
- **Manages weights**: saves new best weights to `/opt/gpt-sovits/custom_weights/`, backs up previous weights to `backup_prev/`, and tracks state in `state.json` and `history.jsonl`.
- Uses a curated set of **verified clips** (8 clips with known Great Sage dialogue) as ground-truth references.

### Dataset Curation Scripts (orin-nano)

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts for filtering and curating the training dataset to isolate clean Great Sage voice samples. Fetched for inspection via the **`inspect-tts-env.yml`** playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/` |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |

### Service & Port Map

- **pi4-worker-01**: Piper server runs as a Python HTTP server (default port from `server.py`), serving WAV responses.
- **orin-nano**:
  - **GPT-SoVITS v2 backend** — listens on `127.0.0.1:9880` (inference engine).
  - **TTS Adapter (FastAPI)** — proxies and enhances requests to the backend; exposes `/health` and `/v1/audio/speech`.
  - **`raphael-tts`** — systemd unit restarted by `deploy-orin-kokoro.yml` after deployment.

### Data Flow

1. A client sends text to the **TTS Adapter** (`/v1/audio/speech`).
2. The adapter normalizes cadence, syncs weights if changed, and forwards the request to the **GPT-SoVITS backend** on port 9880.
3. Audio chunks stream back through the adapter to the client.
4. Independently, the **Piper server** on pi4-worker-01 handles lightweight synthesis requests directly.
5. The **nightly trainer** evaluates model quality, promotes better weights, and updates the voice profile — closing the loop on voice quality improvement.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:51 AM EST.*
