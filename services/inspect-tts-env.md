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

Deployed via the **`deploy_tts.yml`** Ansible playbook, which SSHes into `worker-01`, sets the system clock, and writes the full `server.py` in-place.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

The heavier synthesis engine running on the Orin Nano. Key components:

- **GPT-SoVITS backend** on port **9880** (`127.0.0.1:9880`) — the core inference server handling GPT and SoVITS weight loading, streaming audio generation.
- **TTS Adapter Sidecar** (`tts_adapter_server.py`) — a **FastAPI** application that fronts the GPT-SoVITS backend. It:
  - Loads a **voice profile** from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, weights, sampling params).
  - **Syncs weights** to the backend via `set_gpt_weights` / `set_sovits_weights` API calls when the profile changes.
  - Normalizes "Great Sage" cadence (e.g., `"Notice."` → `"Notice,"`).
  - Streams audio chunks back to callers via `/v1/audio/speech` (POST).
  - Exposes `/health` with current weight and voice status.
- **Nightly Trainer** (`nightly_tts_trainer.py`) — a Python script that:
  - Trims and prepares training WAVs (highpass filter, silence removal, resample to 32 kHz mono).
  - Extracts **MFCC profiles** (20 coefficients, mean + std) for audio similarity scoring.
  - Runs **benchmark evaluations** against fixed prompts, comparing candidate output to reference clips.
  - Tracks state in `nightly_eval/state.json` and history in `nightly_eval/history.jsonl`.
  - Manages weight backups in `/opt/gpt-sovits/custom_weights/backup_prev/`.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts on `orin-nano` under `/opt/raphael-tts-dataset/` for filtering and preparing reference audio clips. Fetched to the control node via the **`inspect-tts-env.yml`** Ansible playbook using `ansible.builtin.fetch`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, sets clock, restarts Piper |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/orin-tts-inspect/` |

### Port & Data Flow Summary

- **worker-01 (Piper):** Serves TTS via HTTP. Text in → espeak-ng IPA → ONNX inference → Raphael DSP → WAV out.
- **orin-nano (GPT-SoVITS):** Backend listens on **port 9880**. The FastAPI adapter proxies requests, syncs weights, and streams audio. The nightly trainer hits the same backend at `127.0.0.1:9880` for evaluation.

### Key Paths on `orin-nano`

- Training data: `/opt/raphael-tts-dataset/train_sage/wavs/`
- Isolated clips: `/opt/raphael-tts-dataset/isolated/`
- Eval outputs: `/opt/raphael-tts-dataset/nightly_eval/`
- Weights: `/opt/gpt-sovits/custom_weights/`
- Voice profile: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`

### Verified Reference Clips

The nightly trainer uses a set of **8 verified clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) as ground-truth references for evaluation, ensuring the model maintains consistent voice quality across known phrases.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:38 PM EST.*
