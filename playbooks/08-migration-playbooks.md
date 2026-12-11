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
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, and `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master staging (`/tmp/kokoro-stage/`).
5. **DSP parameters** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch-lift values (MSE loss 0.20101).
6. **STT server** — Writes a FastAPI server script with the homelab vocabulary prompt baked in for domain-specific transcription accuracy.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

This is a two-play playbook that cross-copies compiled binaries and deploys a fast triage LLM:

**Play 1 — Package from agx-orin:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the Ansible control plane

**Play 2 — Deploy on orin-nano:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories
- Unarchives the ARM64 binaries onto orin-nano
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face (300s timeout)
- Installs `raphael-router.service` as a systemd unit running `llama-server` on port `8085` with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload)
- Enables and starts the service with `Restart=always` / `RestartSec=5`

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it across the cluster:

**Play 1 — Export on thinkpad-p53:**
- Finds the newest Lightning `.ckpt` checkpoint (excluding the base `amy-medium-base.ckpt`)
- Exports it to ONNX format via `piper.train.export_onnx`
- Copies `config.json` alongside as `raphael.onnx.json`
- Fetches both artifacts to ai-master staging (`/tmp/raphael-voice/`)
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53

**Play 2 — Deploy on agx-orin:**
- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` and verifies health at `http://localhost:8880/health` (5 retries, 1s delay)

**Play 3 — Retire on worker-01:**
- Stops and disables legacy `raphael-tts` on worker-01 (with `ignore_unreachable: true` for graceful handling)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook (not a fully automated playbook) for moving the OtterWiki container:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to target node, preserving UIDs/GIDs
3. **Update IaC** — Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `ansible-playbook --check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host

---

## How It All Wires Together

All playbooks follow a consistent pattern:

- **Staging through ai-master** — Models and artifacts are staged in `/tmp/` on ai-master, then fetched/copied to targets. This keeps ai-master as the build/staging hub without running production services.
- **Systemd for persistence** — Every deployed service gets a systemd unit with `Restart=always`, ensuring crash recovery without manual intervention.
- **Idempotent verification** — Playbooks use `--check --diff` dry runs, health-check endpoints with retries, and `creates:` guards to avoid redundant work.
- **Cluster drift detection** — The lab-runner tools compare defined vs. detected roles/services per node, flagging `DRIFT` when reality diverges from IaC state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text; raphael-stt on orin-nano handles all transcription |
| **TTS** | Text-to-Speech | Generates voice output; Kokoro-82M ONNX model with custom DSP gives Raphael its voice |
| **RAG** | Retrieval-Augmented Generation | Lets the LLM query a vector DB (Qdrant) for grounded, up-to-date knowledge |
| **DSP** | Digital Signal Processing | Pitch lift, reverb taps, and pre-emphasis shape the TTS output quality |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing inference across

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:03 PM EST.*
