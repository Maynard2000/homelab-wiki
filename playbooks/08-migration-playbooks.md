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
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/` to the Orin Nano's kokoro directory.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters.
6. **STT server** — Writes a FastAPI server script with the homelab vocabulary prompt baked in, exposing `/health` and `/v1/audio/transcriptions` endpoints.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M quantized GGUF) served via `llama-server` on port `8085` with 8192 context and full GPU offload (`--n-gpu-layers 99`).

### How It Works

1. **Cross-node artifact transfer** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` (which has precompiled ARM64 SM87 binaries), fetches the tarball to the control plane, then deploys it to `orin-nano`.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face directly onto orin-nano.
3. **Systemd unit** — Installs `raphael-router.service` running as user `maynard` with `LD_LIBRARY_PATH` pointing to the llama build and CUDA libs. Restarts on failure with a 5-second delay.

---

## 3. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

A three-phase playbook that retires legacy TTS and deploys a fine-tuned voice:

1. **Export on `thinkpad-p53`** — Finds the newest Lightning checkpoint (excluding the base model), exports it to ONNX format via `piper.train.export_onnx`, and fetches the artifacts to ai-master staging at `/tmp/raphael-voice/`.
2. **Deploy on `agx-orin`** — Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `http://localhost:8880/health` until it returns 200.
3. **Retire on `pi4-worker-01`** — Stops and disables the legacy `raphael-tts` service (tolerates unreachable hosts).

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the wiki container:

1. **Stop** — `docker-compose down` on the source node.
2. **Sync** — `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory to the target, preserving UIDs.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads correctly, then clean up the old host.

---

## Key Design Patterns

- **Stateless control plane** — ai-master never holds persistent model weights or vector stores; it only stages artifacts temporarily.
- **Cross-node fetch/copy** — Playbooks use `ansible.builtin.fetch` to pull artifacts to the control plane, then `ansible.builtin.copy` to push them to the target, enabling air-gapped or multi-hop transfers.
- **Idempotent systemd management** — All services use `daemon_reload: true` and `Restart=always` for self-healing.
- **Health-gated cutover** — The voice migration polls the TTS health endpoint before declaring success, preventing silent failures.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:06 AM EST.*
