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

- **raphael-stt** (port `8001`) — Speech-to-text using faster-whisper (`small.en` model, int8 quantization) with a homelab vocabulary prompt for domain-specific terms
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb)
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master staging at `/tmp/kokoro-stage/`.
5. **DSP parameters** — Writes `raphael_dsp.json` with mathematically fitted Great Sage voice parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb with MSE loss 0.201).
6. **STT server** — Deploys a FastAPI server with homelab vocabulary prompt covering terms like "Raphael", "SeaweedFS", "Qdrant", "Proxmox", etc.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys the fast triage router LLM on Orin Nano using precompiled ARM64 SM87 binaries from the AGX Orin.

### Two-Phase Process

**Phase 1 — Package from AGX Orin:**
- Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the Ansible control plane

**Phase 2 — Deploy on Orin Nano:**
- Unarchives precompiled binaries to `/opt/llama.cpp/build/`
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/`
- Installs `raphael-router.service` systemd unit running `llama-server` on port `8085` with 8192 context size and full GPU offload (`--n-gpu-layers 99`)
- Enables and starts the service with auto-restart on failure

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned voice checkpoint from the training node and deploys it to the production TTS service, then retires legacy TTS instances.

### Three-Phase Process

**Phase 1 — Export on `thinkpad-p53`:**
- Finds the newest `.ckpt` file (excluding `amy-medium-base.ckpt`)
- Exports to ONNX format via `piper.train.export_onnx`
- Copies `config.json` alongside as `raphael.onnx.json`
- Fetches both files to control plane at `/tmp/raphael-voice/`
- Stops and disables legacy `raphael-tts` on thinkpad-p53

**Phase 2 — Deploy on `agx-orin`:**
- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` service
- Verifies health at `http://localhost:8880/health` (retries 5× with 1s delay)

**Phase 3 — Retire on `pi4-worker-01`:**
- Stops and disables legacy `raphael-tts` (ignores unreachable hosts)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

### What It Does

A manual runbook for moving the OtterWiki container and its data to a new node.

### Steps

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source
2. **Sync data** — `rsync -aHAX --numeric-ids` from `/opt/otterwiki/app-data/` to target node, preserving UIDs/GIDs
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host

---

## Data Flow Summary

```
thinkpad-p53 ──(ONNX export)──→ ai-master ──(copy)──→ agx-orin
agx-orin ──(tar.gz binaries)──→ control plane ──(unarchive)──→ orin-nano
ai-master ──(staged models)──→ orin-nano (Kokoro, voices)
any host ──(rsync)──→ target node (OtterWiki data)
```

All playbooks run under `become: true` (root), use the `maynard` user for file ownership on edge nodes, and rely on the Ansible inventory at `~/homelab-iac/inventory.ini` for host resolution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:01 AM EST.*
