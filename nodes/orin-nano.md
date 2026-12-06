# Node Deep-Dive: orin-nano

## Hardware Profile

The Orin Nano is an NVIDIA Jetson Orin NX Engineering Reference Developer Kit — a compact edge-AI board that serves as the homelab's **sensory hub** and **memory/RAG host**.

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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "Qdrant," and "Proxmox." The service runs from `/opt/raphael-multimodal/stt/` inside a shared Python venv at `/opt/raphael-multimodal/venv`, launched via `uvicorn server:app --host 0.0.0.0 --port 8001`.

### raphael-rag (Port 8002)

The RAG API server lives at `/opt/raphael-rag/` and queries the local Qdrant instance on port 6333. When the LLM tier needs context, it calls this API, which performs vector similarity search against stored embeddings and returns relevant document chunks. Qdrant's persistent storage is at `/opt/raphael-rag/qdrant_storage/` with a cache directory at `/opt/raphael-rag/cache/`.

### raphael-mapper (Port 8003)

Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), this service runs under a dedicated system user `raphael` (nologin shell, no home directory) from `/opt/raphael-mapper/`. It has its own isolated Python venv and parses codebases and web structures using AST analysis to produce contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a quick first-pass intent classifier that can route requests to heavier models on other nodes (the AGX Orin's 35B model or the Z170N's 14B coder model).

### nfs-server (Port 2049)

Standard kernel NFS export of the NVMe drive, allowing other homelab nodes to mount Raphael's storage for shared data access.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's documentation — including this page.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — The main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`
3. Builds a shared Python venv with `faster-whisper`, `kokoro-onnx`, `FastAPI`, `uvicorn`, `onnxruntime`, `soundfile`, and `numpy`
4. Copies pre-staged Kokoro-82M ONNX model and voice bundles from `ai-master`
5. Writes DSP parameters (`raphael_dsp.json`) with mathematically fitted pitch/pre-emphasis/reverb settings
6. Writes the STT server code with homelab vocabulary prompt
7. Generates systemd unit files for each service
8. Enables and starts all services, then verifies health endpoints with retries

**`deploy_mapper.yml`** — Separate playbook for the AST mapper, creating a dedicated `raphael` system user and isolated venv at `/opt/raphael-mapper/`.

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

Key details: services run as user `maynard`, auto-restart on failure with a 5-second backoff, and depend on both network and Docker being up.

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
raphael-router (:8085) ← intent classification ← text
       ↓ (routes to heavier tier if needed)
raphael-rag (:8002) → queries qdrant (:6333) → context chunks → LLM
```

The node also previously hosted a TTS sidecar (Kokoro-82M on port 8880) as part of the migration, though it is not listed among currently detected running services — suggesting it may have been consolidated or is on-demand.

### Migration Context

The playbook explicitly decommissions these same services from the AGX Orin after confirming health on the Orin Nano, making this node the authoritative host for sensory and RAG workloads. The AGX Orin retains only its `llama-server` (port 8080, Qwen4-35B model) for deep strategic reasoning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:38 UTC.*
