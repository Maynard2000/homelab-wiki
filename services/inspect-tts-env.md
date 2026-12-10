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
- Applies a custom **Raphael DSP** post-processing chain: +4% pitch lift (crystalline tone) and an 11 ms harmonic shimmer at 18% wet mix.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Exposes a `/health` endpoint and a synthesis endpoint returning raw WAV bytes.

### GPT-SoVITS v2 Backend (`orin-nano`, port 9880)

The heavy-lift neural TTS engine running on the Orin Nano's GPU. It accepts JSON payloads with text, reference audio, and generation parameters (`top_k`, `top_p`, `temperature`). The nightly trainer evaluates model quality by hitting this backend at `127.0.0.1:9880`.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend. It:

- Normalizes "Great Sage" cadence (e.g., converts `"Notice."` → `"Notice,"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with fallback defaults (reference clip `sage_0026_trim.wav`, `temperature=0.55`, `speed_factor=1.06`).
- Hot-swaps GPT and SoVITS weights via the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes.
- Streams audio chunks back to callers in 4 KB increments.
- Exposes `/health` and `/v1/audio/speech`.

### Nightly Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Prepares** training WAVs by trimming silence, applying highpass filtering, and resampling to 32 kHz mono via `ffmpeg`.
- **Extracts MFCC profiles** (20 coefficients, mean + std) from reference clips using `librosa` for quality comparison.
- **Evaluates** the current model against three benchmark prompts, comparing output MFCCs to reference embeddings.
- **Manages state** via `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up** weights to `/opt/gpt-sovits/custom_weights/backup_prev/` before promoting new ones.
- Uses a curated set of **verified clips** (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) as ground-truth references.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py` and restarts the Piper service |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS variant |

### Data Flow

1. **Piper path (Pi 4):** Caller → HTTP GET/POST → `server.py` → espeak-ng phonemization → ONNX inference → Raphael DSP → WAV response.
2. **GPT-SoVITS path (Orin Nano):** Caller → `tts_adapter_server.py` (FastAPI) → cadence normalization → weight sync → GPT-SoVITS backend (`:9880`) → streamed audio chunks.
3. **Training loop (Orin Nano):** `nightly_tts_trainer.py` → ffmpeg prep → GPT-SoVITS inference at `:9880` → MFCC evaluation → weight promotion or rollback.

### Key Ports

- **9880** — GPT-SoVITS API on `orin-nano` (localhost-bound, accessed by adapter and trainer).
- **Piper server port** — Configured in `server.py` on `pi4-worker-01` (HTTP, serves `/health` and synthesis).

### Legacy Retirement

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the old `raphael-tts` systemd service on `pi4-worker-01`, ensuring no stale services conflict with the current Piper deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:46 PM EST.*
