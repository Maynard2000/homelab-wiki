# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes.

---

## Overview of Migration Playbooks

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Move STT, TTS, and RAG sidecars off AGX Orin onto Orin Nano | agx-orin → orin-nano |
| `deploy_tier0_router.yml` | Deploy the fast triage router LLM (Qwen2.5-3B) on Orin Nano | agx-orin (build artifacts) → orin-nano |
| `offload-thread-state.yml` | Relocate chat thread/history JSON from ai-master to Orin Nano NVMe | ai-master → orin-nano (NFS mount) |
| `migrate-raphael-voice.yml` | Export fine-tuned ONNX voice model and deploy to TTS services | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container and data to a new node | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

### What It Does

This playbook deploys three Tier-0 services on the Orin Nano and then decommissions them from the AGX Orin:

- **raphael-stt** (port `8001`) — Speech-to-text using faster-whisper (`small.en` model, int8 quantization)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`), all owned by user `maynard`.
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) from ai-master staging at `/tmp/kokoro-stage/`.
5. **DSP parameters** — Writes `raphael_dsp.json` with fitted pitch lift (1.08), pre-emphasis (0.085), comb-filter taps/gains, and stereo delay (6.8 ms).
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt to bias Whisper transcription toward infrastructure terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services with `daemon_reload: true`.
8. **Health verification** — Polls `http://localhost:{port}/health` on all three services (10 retries, 2-second delay) to confirm they are live.
9. **Decommission from AGX Orin** — A second play targets `agx-orin` and stops/disables the same three services there, freeing GPU and CPU resources.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) served by `llama-server` on port `8085` with 8192 context and full GPU offload (`--n-gpu-layers 99`).

### Deployment Steps

1. **Cross-node artifact transfer** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` (precompiled ARM64 SM87 binaries), fetches the tarball to the control plane, then unarchives it on `orin-nano` at `/opt/llama.cpp/build/`.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
3. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run as user `maynard` with `LD_LIBRARY_PATH` pointing to the llama.cpp build and CUDA libs. Restarts on failure with a 5-second backoff.
4. **Enable and start** — Activates the service immediately.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves persistent chat thread and history JSON files off ai-master onto Orin Nano's NVMe via NFS, keeping the control plane stateless.

### Deployment Steps

| Step | Detail |
|---|---|
| Install NFS client | `nfs-common` on ai-master |
| Create mount point | `/mnt/raphael-state` owned by `maynard` |
| Persistent NFS mount | Mounts `orin-nano:/opt/raphael-state` with `_netdev,nofail,soft,timeo=30,retrans=3` |
| Conditional copy | If `chat_threads.json` exists locally on ai-master but not remotely, copies it to the NFS mount (mode `0664`) |
| Cleanup | Deletes `chat_threads.json` and `chat_history.json` from ai-master's `lab-runner` directory |

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from `thinkpad-p53` as an ONNX model, deploys it to `agx-orin`, and retires legacy TTS services on other nodes.

### Data Flow

```
thinkpad-p53 (training) → fetch to ai-master (/tmp/raphael-voice/) → copy to agx-orin (/opt/raphael-multimodal/tts/voices/)
```

1. **Checkpoint discovery** — Finds the newest `.ckpt` file under `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts`, excluding the base model.
2. **ONNX export** — Runs `piper.train.export_onnx` to produce `raphael.onnx` alongside its config.
3. **Deploy and restart** — Copies both files to `agx-orin`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
4. **Legacy cleanup** — Stops and disables `raphael-tts` on `thinkpad-p53` and `pi4-worker-01`.

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving OtterWiki to a new node:

1. **Stop** the container on the source with `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` via `rsync -aHAX --numeric-ids` to the target.
3. **Update** the `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then dry-run with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then decommission the old host.

---

## Port & Service Summary

| Service | Port | Node | Systemd Unit |
|---|---|---|---|
| raphael-stt | 8001 | orin-nano | `raphael-stt.service` |
| raphael-tts | 8880 | orin-nano (migrated from agx-orin) | `raphael-tts.service` |
| raphael-rag | 8002 | orin-nano | `raphael-rag.service` |
| Qdrant | 6333 | orin-nano | (managed by raphael-rag) |
| raphael-router | 8085 | orin-nano | `raphael-router.service` |
| Raphael control plane | 8090 | ai-master | (lab-runner) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:19 AM EST.*
