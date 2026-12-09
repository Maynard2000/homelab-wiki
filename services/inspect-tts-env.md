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
- Applies custom **Raphael DSP**: a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer (18% wet mix) for a "Voice of the World" effect.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Exposes a `/health` endpoint and a synthesis endpoint returning WAV audio.
- Deployed via the `deploy_tts.yml` Ansible playbook, which writes the server script and restarts the service.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

The heavy-weight engine running on the Orin Nano's GPU. The core GPT-SoVITS inference server listens on **port 9880** and accepts synthesis requests with reference audio for voice cloning.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** application that acts as a unified front-end to the GPT-SoVITS backend. Key responsibilities:

- **Voice profile management**: Loads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with defaults for reference audio (`sage_0026_trim.wav`), sampling parameters (`top_k=5`, `top_p=0.85`, `temperature=0.55`), and speed factor (`1.06`).
- **Weight hot-swapping**: Calls `set_gpt_weights` and `set_sovits_weights` endpoints on the backend when the profile changes.
- **Cadence normalization**: Rewrites "Great Sage" speech patterns (e.g., `"Notice."` → `"Notice,"`) for natural delivery.
- **Streaming synthesis**: Exposes `/v1/audio/speech` (POST) and `/health` (GET), streaming audio chunks from the backend.
- **DSP overlay**: References `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for post-processing.

### Nightly Training Loop (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs nightly to fine-tune the Great Sage voice:

- **WAV preparation**: Trims silence, applies highpass filtering at 80 Hz, resamples to 32 kHz mono via `ffmpeg`.
- **MFCC profiling**: Extracts 20-dimension MFCC features (mean + std) using `librosa` for voice similarity scoring.
- **Model evaluation**: Synthesizes benchmark prompts against the GPT-SoVITS backend on `127.0.0.1:9880`, comparing output MFCC profiles against verified reference clips.
- **State tracking**: Writes evaluation results to `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends to `history.jsonl`.
- **Weight promotion**: Backs up previous weights to `/opt/gpt-sovits/custom_weights/backup_prev/` before promoting improved checkpoints.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`**: Located on orin-nano, these scripts filter and curate the training dataset to ensure only clean "Great Sage" voice samples are used. Retrieved via the `inspect-tts-env.yml` playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd service |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Service Lifecycle

- **pi4-worker-01**: The legacy `raphael-tts` systemd unit has been **stopped and disabled** via `migrate-raphael-voice.yml`. The Piper server runs independently via `deploy_tts.yml`.
- **orin-nano**: The `raphael-tts` systemd service is **restarted** after Kokoro deployment (`deploy-orin-kokoro.yml`). Health is verified by polling `http://localhost:<tts_port>/health` with up to 5 retries.

### Data Flow

1. **Training data** flows through `curate_refs.py` → `filter_pure_sage.py` → `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Nightly trainer** reads training WAVs, evaluates against the GPT-SoVITS backend on port **9880**, and promotes improved weights.
3. **TTS adapter** loads the best voice profile and proxies synthesis requests to the backend, streaming audio to callers.
4. **Piper on pi4-worker-01** operates independently as a lightweight fallback, applying Raphael DSP to ONNX inference output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:04 AM EST.*
