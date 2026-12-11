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
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/` to `/opt/raphael-multimodal/tts/kokoro/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted parameters (pitch lift, pre-emphasis, multi-tap reverb gains, stereo delay, MSE loss).
6. **STT server** — Writes a FastAPI server (`server.py`) that loads `small.en` Whisper model with a homelab-specific vocabulary prompt to improve transcription accuracy for domain terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

A two-play playbook that packages and deploys the fast triage router LLM:

**Play 1 — Package from agx-orin:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the control plane

**Play 2 — Deploy on orin-nano:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories
- Unarchives the precompiled llama-server binaries
- Downloads **Qwen2.5-3B-Instruct Q4_K_M** GGUF model from Hugging Face
- Installs `raphael-router.service` systemd unit running `llama-server` on port `8085` with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload)
- Enables and starts the service with `Restart=always`

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook for fine-tuned voice model lifecycle:

**Play 1 — Export on thinkpad-p53:**
- Finds the newest Lightning checkpoint (`.ckpt`) excluding the base model
- Exports to ONNX format via `piper.train.export_onnx`
- Copies `config.json` alongside as `raphael.onnx.json`
- Fetches both artifacts to ai-master staging (`/tmp/raphael-voice/`)
- Stops and disables legacy `raphael-tts` service on thinkpad-p53

**Play 2 — Deploy to agx-orin:**
- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` service
- Verifies health via `http://localhost:8880/health` (retries 5× with 1s delay)

**Play 3 — Retire legacy on worker-01:**
- Stops and disables legacy `raphael-tts` on worker-01 (graceful — `ignore_unreachable: true`)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to target node, preserving UIDs/GIDs
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host

---

## Key Design Principles

- **No hardcoded IPs** — All addressing resolves through `inventory.ini` variables (DIR-006)
- **Check before apply** — Every playbook is verified with `--check --diff` before execution (DIR-007)
- **Stateless control plane** — ai-master only stages artifacts; persistent services run on edge nodes
- **Flat Layer 2 network** — No VLAN segmentation; all nodes communicate directly (DIR-004)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 07:58 PM EST.*
