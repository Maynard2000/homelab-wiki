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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize terms like "Raphael," "SeaweedFS," "Orin Nano," "Qdrant," "Tailscale," and other infrastructure jargon that a generic model would mis-transcribe. The service runs under user `maynard` from `/opt/raphael-multimodal/stt` using a shared Python venv at `/opt/raphael-multimodal/venv`.

### raphael-rag (Port 8002)

The RAG API server that bridges the Qdrant vector store and the LLM tiers. It queries Qdrant on port 6333 for semantically relevant context chunks and returns them to the requesting LLM node. Deployed from `/opt/raphael-rag` with its own venv, it uses the same systemd template as STT/TTS — uvicorn serving a FastAPI app on `0.0.0.0:8002`.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`) that creates a system user `raphael`, installs to `/opt/raphael-mapper`, and provisions its own Python venv. It parses codebases and web structures to build navigable contracts for the homelab's code.

### raphael-router (Port 8085)

A lightweight local LLM inference endpoint running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a quick intent classifier that can route incoming requests to the appropriate heavier model tier (tier-1 on maynard-Z170N or tier-2 on AGX Orin) without burning GPU cycles on the larger nodes.

### qdrant (Port 6333)

The Qdrant vector similarity database. Stores document embeddings produced during ingestion and serves nearest-neighbor queries to raphael-rag. Its persistent storage lives at `/opt/raphael-rag/qdrant_storage` on the NVMe drive.

### nfs-server (Port 2049)

Exports the NVMe filesystem over NFS so other homelab nodes can mount Raphael's data directories (RAG storage, model caches, wiki content) without duplicating them locally.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's living documentation — including this page. Runs as a systemd service on port 8080.

## Deployment & Wiring

### Ansible Playbooks

All services on orin-nano are provisioned via Ansible from the `homelab-iac` repository:

| Playbook | What It Deploys |
|----------|----------------|
| `migrate-tier0-to-orin-nano.yml` | STT, TTS, RAG sidecars + Qdrant; decommissions them from AGX Orin |
| `deploy_mapper.yml` | raphael-mapper service |

The **migration playbook** is the primary deployment vehicle. It:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache)
3. Builds a shared Python venv and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, and friends
4. Copies pre-staged Kokoro-82M ONNX model weights and voice bundles from `ai-master`
5. Writes a custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted pitch, pre-emphasis, and reverb taps for the "Great Sage" voice
6. Writes the STT server code with the homelab vocabulary prompt
7. Generates systemd unit files for each service using a templated loop
8. Enables and starts all services, then health-checks each `/health` endpoint with 10 retries at 2-second intervals
9. Decommissions the same services from AGX Orin (stop + disable)

### Systemd Unit Template

Every Python-based service uses an identical unit structure:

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

Key properties: runs as `maynard`, auto-restarts on failure after 5 seconds, binds all interfaces, and starts after networking and Docker are up.

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
raphael-rag (:8002) ←→ qdrant (:6333) → context chunks
                                        ↓
raphael-router (:8085) → intent classification → routes to tier-1 or tier-2
```

The Orin Nano sits at the **front of the pipeline**: it captures and transcribes voice, retrieves relevant context from its vector store, and can perform fast triage routing before handing off to heavier inference nodes. NFS exports ensure its data is accessible cluster-wide.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:37 UTC.*
