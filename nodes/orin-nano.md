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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "AGX Orin," "Tailscale," "Qdrant," and other infrastructure names. The model runs on `device="auto"` which leverages the Orin's GPU when available. A `/health` endpoint returns node identity and model info for monitoring.

### raphael-rag (Port 8002)

The RAG API server that sits between the LLM tiers and Qdrant. It queries the vector database at `localhost:6333` and returns relevant context chunks. Its data lives under `/opt/raphael-rag/` with a dedicated `qdrant_storage` directory and a `cache` folder. The service runs as user `maynard` via uvicorn.

### raphael-mapper (Port 8003)

Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), this service runs under a dedicated system user `raphael` (nologin shell, no home directory). It installs to `/opt/raphael-mapper/` with its own isolated Python venv. It parses codebases and web structures using AST analysis to build contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct** quantized to Q4_K_M GGUF format. This is the node's future role as `tier-0-fast-triage-router` — a fast first-pass intent classifier that can route requests to the heavier models on the AGX Orin (Qwen4-35B) or the Z170N (qwen2.5-coder-14b) without burning their context windows on trivial queries.

### qdrant (Port 6333)

The vector similarity search engine. Stores document embeddings produced by the RAG pipeline. Runs as a systemd service (`qdrant.service`) and is accessed by `raphael-rag` on localhost.

### nfs-server (Port 2049)

Kernel NFS server exporting the NVMe volume so other homelab nodes can mount Raphael's shared data directories over the gigabit LAN.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's living documentation — including this page.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — the main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal/` (for STT/TTS) and `/opt/raphael-rag/` (for RAG + Qdrant storage)
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`
4. Copies pre-staged Kokoro-82M ONNX model files and writes custom DSP parameters (`raphael_dsp.json`)
5. Writes the STT server code with the homelab vocabulary prompt
6. Generates systemd unit files for `raphael-stt`, `raphael-tts`, and `raphael-rag` — each running as user `maynard`, executing `uvicorn server:app --host 0.0.0.0 --port <port>`, with `Restart=always` and `RestartSec=5`
7. Enables and starts all services, then verifies health endpoints with 10 retries at 2-second intervals
8. **Decommissions** the same services from the AGX Orin (stops and disables them there)

**`deploy_mapper.yml`** — a standalone playbook for the AST mapper that creates a dedicated `raphael` system user, sets up `/opt/raphael-mapper/`, and builds its own venv.

### Systemd Unit Pattern

All Raphael services follow a uniform template:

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

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-router (:8085) → intent classification
                                        ↓
                              raphael-rag (:8002) → queries qdrant (:6333)
                                        ↓
                              context chunks → heavy LLM tiers (AGX Orin / Z170N)
```

The Orin Nano acts as the **entry point** for voice interactions and the **memory layer** for the entire homelab. It triages quickly with its 3B model, retrieves relevant context from Qdrant, and forwards enriched prompts to the larger models on other nodes. The NFS export at port 2049 ensures all nodes can access shared data without duplication.

### Drift Status

The node reports **zero drift** — all seven defined services are detected and running. The `raphael-router` model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is confirmed loaded on port 8085.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:41 UTC.*
