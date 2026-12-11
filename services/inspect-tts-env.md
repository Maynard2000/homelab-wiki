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
- Outputs 16-bit PCM WAV via a hand-built RIFF header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the `deploy_tts.yml` Ansible playbook, which pushes the server script to `/opt/piper/server.py` and restarts the service.

### GPT-SoVITS v2 Engine (orin-nano, port 9880)

The heavy-weight neural TTS backend running on the Orin Nano's GPU. It provides:

- **Zero-shot voice cloning** from a reference audio clip + its transcript.
- **Streaming chunked audio** output for low-latency playback.
- **Hot-swappable weights** via `set_gpt_weights` and `set_sovits_weights` API endpoints.
- Tuned generation parameters: `top_k=5`, `top_p=0.85`, `temperature=0.6`.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend and adds:

- **Voice profile management** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for the active GPT weights, SoVITS weights, reference audio path, and generation parameters.
- **Automatic weight syncing** — before each synthesis request, it checks whether the backend has the correct GPT and SoVITS weights loaded; if not, it calls the backend's weight-loading endpoints.
- **Sage cadence normalization** — regex-based text preprocessing that formats Great Sage's characteristic speech patterns (e.g., `"Notice."` → `"Notice,"`).
- **Streaming passthrough** — chunks the backend's audio response in 4 KB blocks for real-time streaming.
- **OpenAI-compatible endpoint** at `POST /v1/audio/speech` accepting `input`, `voice`, `speed`, and `stream` parameters.
- **Health endpoint** at `GET /health` reporting active weights and engine status.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

- **Audio preparation** — trims silence, applies highpass filtering (80 Hz), resamples to 32 kHz mono via `ffmpeg`.
- **MFCC profiling** — extracts 20-dimensional Mel-frequency cepstral coefficients using `librosa` for voice similarity scoring.
- **Benchmark evaluation** — synthesizes three fixed test prompts, compares output MFCC profiles against verified reference clips (8 curated "Great Sage" lines).
- **State tracking** — writes results to `state.json` and appends to `history.jsonl` for trend analysis.
- **Weight promotion** — copies improved weights to `/opt/gpt-sovits/custom_weights/` with backups in `backup_prev/`.

### Dataset Curation Scripts (orin-nano)

- **`curate_refs.py`** — selects and prepares reference audio clips for training.
- **`filter_pure_sage.py`** — filters the dataset to retain only verified Great Sage voice clips.

Fetched for inspection via the `inspect-tts-env.yml` Ansible playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Pushes `server.py`, restarts Piper |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys TTS adapter, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/` for review |

### Data Flow

1. **Text input** arrives at the TTS adapter (`orin-nano`) via `POST /v1/audio/speech`.
2. The adapter **normalizes cadence**, loads the voice profile, and **syncs weights** to the GPT-SoVITS backend on `127.0.0.1:9880`.
3. GPT-SoVITS synthesizes audio using the reference clip and loaded weights, returning a **streamed WAV response**.
4. The adapter **passes through chunks** to the caller in real time.
5. On `worker-01`, the **Piper server** operates independently — it receives text, runs ONNX inference locally, applies Raphael DSP, and returns WAV.

### Ports & Services

- **GPT-SoVITS backend**: `127.0.0.1:9880` on `orin-nano`
- **TTS adapter**: FastAPI sidecar on `orin-nano` (systemd unit: `raphael-tts`)
- **Piper server**: HTTP server on `worker-01` (deployed via `deploy_tts.yml`)

### Nightly Training Loop

The trainer runs on `orin-nano`, reads from `/opt/raphael-tts-dataset/train_sage/wavs/`, evaluates against benchmark prompts via the local GPT-SoVITS API, and promotes improved weights to `/opt/gpt-sovits/custom_weights/`. State is persisted in `nightly_eval/state.json`.

---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:43 AM EST.*
