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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "Qdrant," and "Proxmox." The server exposes a `/health` endpoint for liveness checks. It runs from `/opt/raphael-multimodal/stt/` inside a shared Python venv at `/opt/raphael-multimodal/venv`, launched via `uvicorn server:app --host 0.0.0.0 --port 8001`.

### raphael-rag (Port 8002)

The RAG API server that sits between the LLM tiers and Qdrant. It queries the vector database for semantically relevant context chunks and returns them so the LLM can produce grounded answers. Deployed from `/opt/raphael-rag/` with its own systemd unit. Qdrant's persistent storage lives at `/opt/raphael-rag/qdrant_storage/` and a cache directory at `/opt/raphael-rag/cache/`.

### qdrant (Port 6333)

The vector similarity search engine. It stores document embeddings produced by the RAG pipeline and responds to similarity queries on port 6333. Runs as a standalone systemd service (`qdrant.service`).

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via the `deploy_mapper.yml` Ansible playbook, it creates a dedicated system user (`raphael`), installs to `/opt/raphael-mapper/`, and sets up its own Python virtual environment. It parses codebases and web structures to produce machine-readable contracts.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a quick first-pass classifier that can route incoming requests to the appropriate heavier model tier (the AGX Orin's 35B model or the Z170N's 14B coder model) without burning expensive GPU cycles on simple intent detection.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's living documentation at port 8080.

### nfs-server (Port 2049)

Exports the Orin Nano's NVMe storage over NFS so other homelab nodes can mount Raphael's data directories remotely.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — The main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal/` (STT, TTS, Kokoro) and `/opt/raphael-rag/` (Qdrant storage, cache)
3. Builds a shared Python venv and installs `faster-whisper`, `kokoro-onnx`, `FastAPI`, `uvicorn`, `onnxruntime`, `soundfile`, and `numpy`
4. Copies the Kokoro-82M ONNX model and voice bundle from `ai-master`
5. Writes a custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted pitch, pre-emphasis, and reverb tap settings
6. Writes the STT server code with the homelab vocabulary prompt
7. Generates systemd unit files for `raphael-stt`, `raphael-tts`, and `raphael-rag` — each configured as `Type=simple`, running as user `maynard`, with `Restart=always` and `RestartSec=5`
8. Enables and starts all services, then verifies health endpoints with 10 retries at 2-second intervals
9. Decommissions the old STT/TTS/RAG services from the AGX Orin (stops and disables them)

**`deploy_mapper.yml`** — A separate playbook for the AST mapper that creates a dedicated `raphael` system user (nologin shell), sets up `/opt/raphael-mapper/` with its own venv, and deploys the mapper service on port 8003.

### Systemd Unit Pattern

All Raphael services follow a consistent template:

```ini
[Unit]
Description=<service description>
After=network.target docker.service

[Service]
Type=simple
User=maynard
WorkingDirectory=<service directory>
ExecStart=<venv>/bin/uvicorn server:app --host 0.0.0.0 --port <port>
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Each unit starts after networking and Docker, auto-restarts on failure with a 5-second backoff, and binds to all interfaces.

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
raphael-router (:8085) ← intent classification ← user query
         ↓ (routes to appropriate tier)
    AGX Orin (:8080, 35B) or Z170N (:8080, 14B)
         ↓ (needs context?)
raphael-rag (:8002) → queries qdrant (:6333) → returns chunks
         ↓
    LLM generates grounded response
         ↓
raphael-tts (:8880) → Kokoro-82M → audio output
```

### Network Topology

| Connection | Protocol | Port |
|-----------|----------|------|
| External → STT | HTTP | 8001 |
| External → RAG API | HTTP | 8002 |
| External → Mapper | HTTP | 8003 |
| External → Wiki | HTTP | 8080 |
| External → Router LLM | HTTP | 8085 |
| RAG API → Qdrant | HTTP | 6333 |
| Other nodes → NFS | NFS | 2049 |

The node is reachable at `192.168.1.116` over its Gigabit Ethernet link (`enP8p1s0`). All services bind `0.0.0.0`, making them accessible to other homelab nodes on the local network. The TTS service (port 8880) is deployed by the migration playbook but does not appear in the current detected service list, suggesting it may have been superseded or is managed separately.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:32 UTC.*
