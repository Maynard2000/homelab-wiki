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
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/` and `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master staging (`/tmp/kokoro-stage/`).
5. **DSP configuration** — Writes `raphael_dsp.json` with mathematically fitted parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap reverb (8.0/15.5/24.0 ms), stereo delay 6.8 ms, MSE loss 0.20101.
6. **STT server** — Writes a FastAPI server (`server.py`) that loads `small.en` Whisper model with int8 compute and a hardcoded homelab vocabulary prompt to improve transcription accuracy for lab-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM on the Orin Nano using precompiled ARM64 SM87 binaries from the AGX Orin.

### Deployment Flow

1. **Archive binaries on agx-orin** — Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Unarchive on orin-nano** — Extracts binaries to `/opt/llama.cpp/build/` on the Orin Nano.
3. **Download model** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/`.
4. **Systemd unit** — Installs `raphael-router.service` running `llama-server` on port `8085` with 8192 context size and full GPU offload (`--n-gpu-layers 99`).
5. **Enable & start** — Daemon-reloads and starts the service immediately.

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

### What It Does

A three-phase playbook that exports a fine-tuned voice model and deploys it across the cluster.

### Phase Breakdown

- **Phase 1 — Export on thinkpad-p53**: Finds the newest Lightning checkpoint (excluding `amy-medium-base.ckpt`), exports it to ONNX format via `piper.train.export_onnx`, copies the config alongside, and fetches both files to ai-master staging at `/tmp/raphael-voice/`. Also stops and disables any legacy `raphael-tts` service on thinkpad-p53.
- **Phase 2 — Deploy on agx-orin**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the service loaded the new voice.
- **Phase 3 — Retire on pi4-worker-01**: Stops and disables the legacy `raphael-tts` service on pi4-worker-01 (tolerates unreachable hosts).

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

### Manual Runbook

This is a step-by-step runbook rather than a fully automated playbook:

1. **Stop container** — Run `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node.
2. **Sync data** — Use `rsync -aHAX --numeric-ids` to copy `/opt/otterwiki/app-data/` to the target node, preserving container UIDs.
3. **Update Ansible inventory** — Edit `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml` to point to the new node. Verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up the old host.

---

## Key Design Patterns

- **Stateless control plane**: ai-master never holds persistent model weights or databases; it stages artifacts in `/tmp/` for distribution.
- **Cross-node binary reuse**: The AGX Orin compiles llama.cpp once; the Orin Nano reuses those ARM64 SM87 binaries without recompiling.
- **Health-gated rollouts**: Voice migration polls the TTS health endpoint before declaring success, preventing silent failures.
- **Graceful retirement**: Legacy services on decommissioned nodes are stopped with `failed_when: false` and `ignore_unreachable: true` so the playbook never blocks on dead hosts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:31 PM EST.*
