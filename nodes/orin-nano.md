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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "AGX Orin," "Qdrant," "Tailscale," and other infrastructure names. The server exposes a `/health` endpoint returning node identity and model info. It runs from `/opt/raphael-multimodal/stt/` inside a shared Python venv at `/opt/raphael-multimodal/venv`, launched via `uvicorn server:app --host 0.0.0.0 --port 8001`.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to the LLM tier. It lives at `/opt/raphael-rag/` with persistent vector data in `/opt/raphael-rag/qdrant_storage/` and a cache directory at `/opt/raphael-rag/cache/`. Deployed via the same Ansible playbook pattern as STT, it runs under the `maynard` user with `uvicorn` and auto-restarts on failure.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it creates a dedicated system user `raphael` (nologin shell), installs to `/opt/raphael-mapper/`, and provisions its own isolated Python venv. It parses codebases and web structures to produce machine-readable contracts.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a fast first-pass model for intent classification and routing decisions before queries are escalated to heavier models on other nodes. Currently detected running and loaded on port 8085.

### qdrant (Port 6333)

The Qdrant vector similarity database. Stores document embeddings produced by the RAG pipeline. Other nodes and the RAG API query it over port 6333 for semantic search. Data persists on the NVMe drive.

### nfs-server (Port 2049)

Standard NFS kernel server exporting the Orin Nano's NVMe storage so other homelab nodes can mount Raphael's data directories over the network.

### otterwiki (Port 8080)

A lightweight wiki engine serving as the documentation host for this homelab wiki.

## Deployment & Wiring

### Ansible Playbooks

All services are deployed via Ansible playbooks in `~/homelab-iac/`:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Installs system deps (ffmpeg, libsndfile1, python3-venv), creates directory structure, builds shared venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro-82M ONNX model + voices, writes STT server code, configures systemd units, enables and starts services, verifies health endpoints |
| `deploy_mapper.yml` | `orin-nano` | Creates `raphael` system user, sets up `/opt/raphael-mapper/`, provisions venv, deploys mapper service |

### Systemd Unit Pattern

All Raphael services follow a uniform systemd template:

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

Key characteristics: runs as `maynard`, auto-restarts after 5 seconds on crash, starts after network and Docker are available.

### Directory Layout

```
/opt/raphael-multimodal/
├── venv/              # Shared Python venv (STT + TTS)
├── stt/               # faster-whisper server
│   └── server.py
├── tts/               # Kokoro TTS sidecar
│   └── kokoro/
│       ├── kokoro-v1.0.onnx
│       ├── voices-v1.0.bin
│       └── raphael_dsp.json
/opt/raphael-rag/
├── qdrant_storage/    # Persistent vector data
└── cache/
/opt/raphael-mapper/
├── venv/
└── ...
```

### Health Verification

The migration playbook verifies each service by hitting `http://localhost:<port>/health` with up to 10 retries at 2-second intervals, ensuring all three core services (STT, TTS, RAG) are responsive before declaring deployment complete.

### Data Flow

1. **Audio in** → `raphael-stt` (8001) transcribes via faster-whisper
2. **Text + context query** → `raphael-rag` (8002) queries `qdrant` (6333) for relevant chunks
3. **Routing decision** → `raphael-router` (8085) classifies intent with Qwen2.5-3B
4. **Deep reasoning** → Escalated to heavier models on other nodes (AGX Orin or maynard-Z170N)
5. **Storage sharing** → `nfs-server` (2049) exposes NVMe data to the rest of the homelab

### Drift Status

The node reports **no drift** — all defined services are detected running. The `raphael-router` is currently active on port 8085 with Qwen2.5-3B-Instruct-Q4_K_M.gguf loaded, fulfilling the future `tier-0-fast-triage-router` role ahead of formal role promotion.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:34 UTC.*
