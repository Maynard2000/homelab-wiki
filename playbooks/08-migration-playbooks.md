# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes. All deployments are driven exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before any apply.

---

## Playbook Overview

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploy STT, TTS, and RAG sidecars | ai-master staging → orin-nano |
| `deploy_tier0_router.yml` | Deploy fast triage router LLM | agx-orin → orin-nano |
| `migrate-raphael-voice.yml` | Export & deploy fine-tuned voice | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container + data | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

Deploys three Tier-0 services on **orin-nano**:

- **raphael-stt** (port `8001`) — Speech-to-text via faster-whisper (`small.en`, int8) with a homelab vocabulary prompt for domain terms (Raphael, SeaweedFS, Orin Nano, AGX Orin, etc.)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb at 8/15.5/24 ms)
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master staging (`/tmp/kokoro-stage/`) to `/opt/raphael-multimodal/tts/kokoro/`.
5. **DSP configuration** — Writes `raphael_dsp.json` with mathematically fitted parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap reverb (8.0/15.5/24.0 ms) with gains 0.315/0.2163/0.1275, stereo delay 6.8 ms, MSE loss 0.20101.
6. **STT server** — Writes a FastAPI server (`server.py`) exposing `/health` and `/v1/audio/transcriptions` endpoints, using `small.en` Whisper model with int8 quantization and a hardcoded homelab vocabulary prompt for domain-specific transcription accuracy.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

Deploys the fast triage router LLM on **orin-nano** using precompiled ARM64 binaries from **agx-orin**:

- **raphael-router** (port `8085`) — Qwen2.5-3B-Instruct Q4_K_M GGUF model served via llama-server with 8192 context window and full GPU offload (`--n-gpu-layers 99`)

### Deployment Flow

1. **Archive binaries on agx-orin** — Archives `/opt/llama.cpp/build/bin` to `/tmp/llama-bin-orin.tar.gz` and fetches to control plane.
2. **Unarchive on orin-nano** — Extracts precompiled ARM64 SM87 binaries to `/opt/llama.cpp/build/`.
3. **Download model** — Fetches `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace to `/opt/models/`.
4. **Systemd unit** — Installs `raphael-router.service` with `LD_LIBRARY_PATH` pointing to CUDA libs, auto-restart on failure (5s delay), runs as user `maynard`.

---

## 3. Voice Migration (`migrate-raphael-voice.yml`)

Three-phase playbook that migrates the fine-tuned Raphael TTS voice:

### Phase 1: Export on thinkpad-p53

- Finds the newest Lightning checkpoint (`.ckpt` file), excluding the base `amy-medium-base.ckpt`.
- Exports to ONNX format via `piper.train.export_onnx`, producing `raphael.onnx` + `raphael.onnx.json`.
- Fetches both artifacts to ai-master staging at `/tmp/raphael-voice/`.
- Stops and disables legacy `raphael-tts` service on thinkpad-p53.

### Phase 2: Deploy to agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`.
- Restarts `raphael-tts` service and verifies health at `http://localhost:8880/health` (5 retries, 1s delay).

### Phase 3: Retire legacy on worker-01

- Stops and disables `raphael-tts` on **worker-01** (formerly `pi4-worker-01`). Uses `ignore_unreachable: true` for resilience.

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container between nodes:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source.
2. **Sync data** — `rsync -aHAX --numeric-ids` of `/opt/otterwiki/app-data/` to target node, preserving UIDs/GIDs.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work before cleaning up old host.

---

## Key Design Principles

- **No hardcoded IPs** — All addressing resolves through `inventory.ini` variables (DIR-006).
- **Check before apply** — Every playbook run is preceded by `--check --diff` verification (DIR-007).
- **Stateless control plane** — ai-master never holds persistent state; models and data live on edge nodes (orin-nano, agx-orin).
- **Flat Layer 2** — No VLAN segmentation; all nodes share the same broadcast domain (DIR-004).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:50 PM EST.*
