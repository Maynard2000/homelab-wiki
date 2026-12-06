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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "Qdrant," and "Proxmox." The model runs on `device="auto"`, which leverages the Orin's GPU when available. A `/health` endpoint reports node identity and model status.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks for the LLM tier. It lives under `/opt/raphael-rag` with its own Qdrant storage directory (`qdrant_storage/`) and cache directory. The service runs as user `maynard` via uvicorn.

### raphael-mapper (Port 8003)

Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), this service parses codebases and web structures using AST analysis. It runs under a dedicated system user `raphael` (nologin shell, no home directory) with its own Python venv at `/opt/raphael-mapper/venv`. The install directory is owned by the `raphael` user with mode 0755.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a fast first-pass intent classifier that can route requests to the heavier LLM tiers (maynard's tier-1 or agx-orin's tier-2) without consuming their GPU resources.

### qdrant (Port 6333)

The vector similarity database that stores document embeddings. It runs as a standalone systemd service (`qdrant.service`) and is the backing store for raphael-rag's retrieval queries.

### nfs-server (Port 2049)

Exports the Orin Nano's 465.8 GB NVMe storage over NFS, allowing other homelab nodes to mount Raphael's data directories remotely.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's documentation — including this page.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — The main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory structure under `/opt/raphael-multimodal` (for STT/TTS) and `/opt/raphael-rag` (for RAG/Qdrant)
3. Creates an isolated Python venv at `/opt/raphael-multimodal/venv`
4. Installs Python packages: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`
5. Copies pre-staged Kokoro-82M ONNX model and voice bundles from ai-master
6. Writes DSP parameters (`raphael_dsp.json`) with fitted pitch, pre-emphasis, and reverb settings
7. Writes the STT server code with vocabulary prompt
8. Generates systemd unit files for each service
9. Enables and starts all services, then verifies health endpoints with retries

**`deploy_mapper.yml`** — A separate playbook for the AST mapper service that creates a dedicated `raphael` system user, sets up `/opt/raphael-mapper`, and provisions its own venv.

### Systemd Unit Pattern

All Tier-0 services follow a uniform systemd template:

```ini
[Unit]
Description=<service description>
After=network.target docker.service

[Service]
Type=simple
User=maynard
WorkingDirectory=<service workdir>
ExecStart=<venv>/bin/uvicorn server:app --host 0.0.0.0 --port <port>
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key characteristics: every service runs as user `maynard`, uses uvicorn to serve FastAPI apps, restarts automatically after 5 seconds on failure, and starts after network and Docker are available.

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
raphael-router (:8085) ← intent classification ← text
         ↓ (routes to tier-1/tier-2 if needed)
raphael-rag (:8002) → queries qdrant (:6333) → context chunks → LLM
```

The Orin Nano handles the full sensory-to-retrieval pipeline locally: speech comes in, gets transcribed, optionally triaged by the 3B router model, and enriched with RAG context from Qdrant before being forwarded to heavier LLM tiers on maynard (tier-1, Qwen2.5-coder-14b) or agx-orin (tier-2, Qwen4-35B).

### Decommissioning History

The same migration playbook also decommissions the old STT/TTS/RAG sidecars from the AGX Orin, stopping and disabling those services on that node to avoid duplication.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:48 UTC.*
