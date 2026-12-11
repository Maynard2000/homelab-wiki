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

Deployed via the `deploy_tts.yml` Ansible playbook, which writes the server script directly to `/opt/piper/server.py` and restarts the service.

### GPT-SoVITS v2 Engine (`orin-nano`, port 9880)

The heavy-weight neural TTS backend running on the Orin Nano's GPU. It provides:

- **Zero-shot voice cloning** from a reference audio clip + its transcript.
- **Streaming synthesis** — chunks are yielded as they are generated for low-latency playback.
- **Hot-swappable weights** via `set_gpt_weights` and `set_sovits_weights` API endpoints, allowing the nightly trainer to promote new checkpoints without restarting the server.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend and adds:

- **Voice profile management** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for the current best weights, reference audio, and sampling parameters (`top_k=5`, `top_p=0.85`, `temperature=0.55`, `speed_factor=1.06`).
- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for natural prosody.
- **Automatic weight sync** — before each synthesis request, checks whether the backend has the latest GPT/SoVITS weights and hot-loads them if not.
- **Streaming passthrough** — proxies GPT-SoVITS audio chunks to the caller in real time.
- **`/health` endpoint** reporting node, engine, voice, and active weight filenames.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training and evaluation loop:

1. **Data preparation** — trims and normalizes WAV files (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM).
2. **MFCC profiling** — extracts 20-dimensional MFCC features (mean + std) from reference clips using **librosa** for quality comparison.
3. **Model evaluation** — synthesizes three benchmark prompts, compares output MFCC profiles against verified reference clips, and scores similarity.
4. **Weight promotion** — if the new checkpoint scores better than the current best, it is promoted and the previous weights are backed up to `backup_prev/`.
5. **State tracking** — writes `state.json` and appends to `history.jsonl` for longitudinal quality tracking.

Uses a curated set of **8 verified clips** (IDs 0008–0161) as ground-truth references.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** — selects and prepares reference audio clips for training.
- **`filter_pure_sage.py`** — filters the dataset to retain only clips with the Great Sage voice, removing contamination from other speakers.

Fetched to the control node via the `inspect-tts-env.yml` Ansible playbook for review.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `worker-01` | Writes `server.py`, restarts Piper |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS variant, restarts `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/orin-tts-inspect/` |

### Data Flow

1. **Text input** arrives at the TTS adapter (`tts_adapter_server.py`) on orin-nano.
2. The adapter normalizes cadence, syncs weights to the GPT-SoVITS backend on `127.0.0.1:9880`, and streams audio back.
3. For lightweight/low-latency requests, **worker-01**'s Piper server handles synthesis independently using the ONNX model.
4. **Nightly**, the trainer script re-trains on curated Sage clips, evaluates quality via MFCC comparison, and promotes the best checkpoint.
5. The infra sync tool (`_infra_sync.py`) probes open ports on both nodes to detect service drift and loaded models, keeping the inventory YAML current.

### Key Ports

- **Piper server** — runs on worker-01 (default HTTP port, health at `/health`).
- **GPT-SoVITS backend** — `127.0.0.1:9880` on orin-nano (internal only).
- **TTS adapter** — FastAPI sidecar on orin-nano (exposed port for external requests).

### Systemd Units

- **`raphael-tts`** on orin-nano — managed by `deploy-orin-kokoro.yml`, restarted after deployment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:01 PM EST.*
