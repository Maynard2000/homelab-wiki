# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes.

---

## Overview of Migration Playbooks

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploy STT, TTS, and RAG sidecars on Orin Nano | ai-master staging → orin-nano |
| `deploy_tier0_router.yml` | Deploy fast triage router LLM (Qwen2.5-3B) | agx-orin (build artifacts) → orin-nano |
| `migrate-raphael-voice.yml` | Export fine-tuned ONNX voice model and deploy to TTS | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container and data to a new node | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

### What It Does

This playbook deploys three Tier-0 services on the Orin Nano:

- **raphael-stt** (port `8001`) — Speech-to-text using faster-whisper (`small.en` model, int8 quantization) with a homelab vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Orin Nano, AGX Orin, etc.)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb at 8/15.5/24 ms)
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters (MSE loss 0.201).
6. **STT server** — Deploys a FastAPI server with the homelab vocabulary prompt baked in for domain-specific transcription accuracy.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM on the Orin Nano using precompiled ARM64 SM87 binaries built on the AGX Orin.

### Deployment Flow

1. **Archive binaries on agx-orin** — Tarballs `/opt/llama.cpp/build/bin` and fetches to the control plane.
2. **Unarchive on orin-nano** — Extracts to `/opt/llama.cpp/build/`.
3. **Download model** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/`.
4. **Systemd unit** — Installs `raphael-router.service` running `llama-server` on port `8085` with `--ctx-size 8192 --n-gpu-layers 99`.
5. **Enable & start** — Daemon-reloads and starts the service.

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

### What It Does

A three-phase playbook that exports a fine-tuned voice model and deploys it across the cluster:

| Phase | Host | Action |
|---|---|---|
| Export | `thinkpad-p53` | Find latest `.ckpt`, export to `raphael.onnx` |
| Deploy | `agx-orin` | Copy ONNX + config to TTS voices dir, restart |
| Retire | `pi4-worker-01` | Stop and disable legacy TTS service |

### Key Details

- The export step searches `/opt/piper/piper-repo/lightning_logs` for the newest checkpoint (excluding the base `amy-medium-base.ckpt`).
- Artifacts are fetched to ai-master at `/tmp/raphael-voice/` as a staging relay.
- Post-deploy health check hits `http://localhost:8880/health` on agx-orin with 5 retries.
- The pi4-worker-01 retirement step uses `ignore_unreachable: true` so it won't fail if the node is offline.

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the wiki container between nodes:

1. **Stop** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source.
2. **Sync** — `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory to the target, preserving container UIDs.
3. **Update inventory** — Edit `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up the old host.

---

## How It All Wires Together

All playbooks run from the control plane (ai-master) via `ansible-playbook -i ~/homelab-iac/inventory.ini`. The pattern is consistent:

- **Build on capable hardware** (agx-orin, thinkpad-p53) → **fetch to control plane** → **deploy to edge node** (orin-nano, agx-orin).
- GPU-heavy inference (STT, TTS, LLM) lives on Orin-class devices; the control plane never runs inference.
- Systemd units (`raphael-router.service`, `raphael-tts`) ensure services survive reboots.
- The `setup-agx-orin.yml` playbook handles baseline node provisioning (CUDA paths, build tools, network config) before any migration playbook runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:13 AM EST.*
