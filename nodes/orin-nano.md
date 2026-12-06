# Node Deep-Dive: orin-nano

## Hardware Profile

The Orin Nano is an NVIDIA Jetson Orin NX Engineering Reference Developer Kit, a compact edge-AI board that serves as the homelab's **sensory hub** and **memory/RAG host**.

| Spec | Value |
|------|-------|
| **SoC** | NVIDIA Jetson Orin NX |
| **Architecture** | aarch64 |
| **CPU** | 8× Cortex-A78AE @ 1984 MHz |
| **GPU** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 465.8 GB FLEXXON PCIe M.2 NVMe |
| **Ethernet** | Realtek RTL8111/8168 Gigabit @ 1000 Mb/s (`enP8p1s0`) |
| **Wi-Fi** | Realtek RTL8822CE 802.11ac (present, currently down) |
| **IP** | 192.168.1.116 |
| **BIOS** | 36.4.4 (L4T-based, dated 2025-06-16) |

## Roles

| Role | Status | Meaning |
|------|--------|---------|
| **sensory-hub** | defined & detected | Ingests audio, handles speech-to-text and text-to-speech for the Raphael voice pipeline |
| **memory-rag-host** | defined & detected | Hosts the Qdrant vector database and RAG API that powers Raphael's retrieval-augmented generation |
| **tier-0-fast-triage-router** | future (planned) | Will act as a lightweight first-pass LLM router for quick intent classification |

## Installed Services

Seven services are defined, enabled, and confirmed running on this node:

| Service | Port | Systemd Unit | Purpose |
|---------|------|-------------|---------|
| **nfs-server** | 2049 | `nfs-kernel-server.service` | Exports NVMe storage over NFS so other nodes can mount Raphael's data |
| **qdrant** | 6333 | `qdrant.service` | Vector similarity database — stores embeddings for RAG retrieval |
| **raphael-stt** | 8001 | `raphael-stt.service` | Speech-to-text sidecar using faster-whisper (`small.en`, int8) |
| **raphael-rag** | 8002 | `raphael-rag.service` | RAG API server — queries Qdrant, returns context chunks to the LLM tier |
| **raphael-mapper** | 8003 | `raphael-mapper.service` | AST repo & web contract mapper — parses codebases and web structures |
| **otterwiki** | 8080 | `otterwiki.service` | Lightweight wiki engine (hosts this documentation) |
| **raphael-router** | 8085 | `raphael-router.service` | Fast local LLM inference running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** for triage/routing |

## How Each Service Works

### raphael-stt (Port 8001)
A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize terms like "Raphael," "SeaweedFS," "Qdrant," and "Tailscale." The service lives at `/opt/raphael-multimodal/stt/` and runs under user `maynard`.

### raphael-tts (Kokoro, Port 8880)
Text-to-speech using the Kokoro-82M ONNX model. The model file (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) are pre-staged from the ai-master node. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap delay to shape the voice character. Runs from `/opt/raphael-multimodal/tts/` in the same shared venv as STT.

### raphael-rag (Port 8002)
The RAG API that queries Qdrant for relevant document chunks. Data persists in `/opt/raphael-rag/qdrant_storage/` with a cache directory alongside. This is the memory layer — when Raphael needs to recall facts from documentation or past interactions, this service provides the context.

### raphael-mapper (Port 8003)
Deployed via `deploy_mapper.yml`, this service parses abstract syntax trees from code repositories and maps web contracts. It runs under a dedicated system user `raphael` (nologin shell) with its own venv at `/opt/raphael-mapper/`.

### raphael-router (Port 8085)
A lightweight LLM inference endpoint running Qwen2.5-3B-Instruct quantized to Q4_K_M. This small model handles fast triage — classifying incoming requests and routing them to the appropriate heavier tier (the Z170N's 14B coder or the AGX Orin's larger model).

### otterwiki (Port 8080)
A minimal wiki for homelab documentation. Serves the markdown pages you're reading now.

### nfs-server (Port 2049)
Standard NFS kernel server exporting the NVMe filesystem, allowing other homelab nodes to access Raphael's data stores without duplicating them.

## Deployment & Wiring

All Tier-0 services (STT, TTS, RAG) were migrated to the Orin Nano from the AGX Orin via the Ansible playbook `migrate-tier0-to-orin-nano.yml`. The deployment flow:

1. **System dependencies** installed via apt: `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`
2. **Directory structure** created under `/opt/raphael-multimodal/` and `/opt/raphael-rag/` owned by `maynard`
3. **Shared Python venv** at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`
4. **Systemd units** written to `/etc/systemd/system/` — each service runs as `Type=simple`, user `maynard`, with `Restart=always` and `RestartSec=5`, starting after `network.target` and `docker.service`
5. **Health verification** — the playbook hits `http://localhost:{port}/health` on each service with 10 retries at 2-second intervals
6. **Decommission** — the old AGX Orin copies of these services are stopped and disabled

The mapper service (`deploy_mapper.yml`) was deployed separately with its own user and venv, following the same systemd pattern.

## Data Flow Summary

```
Audio Input → raphael-stt (:8001) → Text → raphael-router (:8085) → Intent Classification
                                                        ↓
                                              raphael-rag (:8002) ←→ qdrant (:6333)
                                                        ↓
                                              Context → Tier-1/Tier-2 LLM
                                                        ↓
                                              raphael-tts (:8880) → Audio Output
```

The Orin Nano is the always-on, low-latency edge of the Raphael system — handling voice I/O, memory retrieval, and fast routing so the heavier inference nodes only wake up for deep work.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:47 UTC.*
