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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "AGX Orin," "Qdrant," "Tailscale," and other infrastructure names. The service runs under user `maynard` from `/opt/raphael-multimodal/stt` using a shared Python venv at `/opt/raphael-multimodal/venv`.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to the LLM tier. It lives at `/opt/raphael-rag` with its own vector storage at `/opt/raphael-rag/qdrant_storage` and cache at `/opt/raphael-rag/cache`. Also runs under user `maynard` via uvicorn.

### raphael-mapper (Port 8003)

Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), this service parses codebases and web structures using AST analysis. It runs under a dedicated system user `raphael` (nologin shell, no home directory) from `/opt/raphael-mapper` with its own isolated Python venv.

### raphael-router (Port 8085)

A lightweight local LLM inference endpoint running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This serves as the fast triage router — the first-pass intent classifier that can quickly route requests to the appropriate heavier model tier (tier-1 on the Z170N or tier-2 on the AGX Orin).

### qdrant (Port 6333)

The vector similarity database that stores document embeddings. The RAG API queries it to find semantically relevant context. Data persists on the NVMe drive.

### nfs-server (Port 2049)

Exports the Orin Nano's NVMe storage over NFS so other homelab nodes can mount Raphael's data directories.

### otterwiki (Port 8080)

A lightweight wiki engine hosting the homelab documentation — including this very page.

## Deployment & Wiring

### Ansible Playbooks

All services are deployed via Ansible from the `homelab-iac` repository:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Installs system deps (ffmpeg, libsndfile1, python3-venv), creates directory structure, builds Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro-82M ONNX model, writes STT/RAG server code, configures systemd units, enables services, verifies health endpoints |
| `deploy_mapper.yml` | `orin-nano` | Creates system user `raphael`, sets up `/opt/raphael-mapper`, builds venv, deploys the AST mapper service |

### Systemd Unit Pattern

All Raphael services follow a consistent systemd template:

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

Services auto-restart on failure with a 5-second backoff.

### Directory Layout

```
/opt/raphael-multimodal/          # Shared root for STT + TTS
├── venv/                        # Shared Python venv (faster-whisper, kokoro-onnx, FastAPI)
├── stt/                         # STT server code
│   └── server.py
├── tts/                         # TTS server code
│   └── kokoro/
│       ├── kokoro-v1.0.onnx
│       ├── voices-v1.0.bin
│       └── raphael_dsp.json     # DSP parameters (pitch, reverb taps, gains)
/opt/raphael-rag/                # RAG API root
├── qdrant_storage/              # Vector DB persistence
└── cache/
/opt/raphael-mapper/             # AST mapper (separate user: raphael)
└── venv/
```

### Health Verification

The migration playbook verifies all services are responsive by hitting `/health` endpoints with retries (10 attempts, 2-second delay):

- `http://localhost:8001/health` — STT
- `http://localhost:8880/health` — TTS
- `http://localhost:8002/health` — RAG

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-router (:8085) → intent classification
                                        ↓
                              raphael-rag (:8002) → queries qdrant (:6333)
                                        ↓
                              Context chunks → LLM tier (AGX Orin or Z170N)
```

The Orin Nano acts as the **entry point** for voice interactions and **memory retrieval**, offloading heavy generation to the tier-1 (Z170N, qwen2.5-coder-14b) and tier-2 (AGX Orin, Qwen4-35B) nodes. The decommission step in the migration playbook explicitly stops and disables the old STT/TTS/RAG services on the AGX Orin to prevent duplicate processing.

### Drift Status

Per `profile_infra.yaml`, the node reports **no drift** — all defined services are detected and running. The `raphael-router` is the only service with a loaded model recorded (`:8085 → Qwen2.5-3B-Instruct-Q4_K_M.gguf`), confirming it's actively serving inference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:35 UTC.*
