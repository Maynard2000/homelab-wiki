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

Eight services are defined, enabled, and confirmed running on this node:

| Service | Port | Systemd Unit | Purpose |
|---------|------|-------------|---------|
| **nfs-server** | 2049 | `nfs-kernel-server.service` | Exports NVMe storage over NFS so other nodes can mount Raphael's data |
| **qdrant** | 6333 | `qdrant.service` | Vector similarity database — stores embeddings for RAG retrieval |
| **raphael-stt** | 8001 | `raphael-stt.service` | Speech-to-text sidecar using faster-whisper (`small.en`, int8) |
| **raphael-rag** | 8002 | `raphael-rag.service` | RAG API server — queries Qdrant, returns context chunks to the LLM tier |
| **raphael-mapper** | 8003 | `raphael-mapper.service` | AST repo & web contract mapper — parses codebases and web structures |
| **otterwiki** | 8080 | `otterwiki.service` | Lightweight wiki engine (hosts this documentation) |
| **raphael-router** | 8085 | `raphael-router.service` | Fast local LLM inference running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** for triage/routing |
| **raphael-tts** | 8880 | `raphael-tts.service` | Text-to-speech sidecar using Kokoro-82M ONNX with custom DSP |

## How Each Service Works

### raphael-stt (Port 8001)

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. The server is seeded with a homelab vocabulary prompt containing terms like "Raphael," "Great Sage," "SeaweedFS," "Orin Nano," "AGX Orin," "Qdrant," "Ansible," "Proxmox," and "Docker" to improve recognition of domain-specific jargon. It runs from `/opt/raphael-multimodal/stt/` inside a shared Python venv at `/opt/raphael-multimodal/venv`, launched via `uvicorn server:app --host 0.0.0.0 --port 8001`.

### raphael-tts (Port 8880)

A FastAPI server using **Kokoro-82M ONNX** (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) for text-to-speech synthesis. The model files are pre-staged from the ai-master node and copied to `/opt/raphael-multimodal/tts/kokoro/`. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters — pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay (8.0 ms, 15.5 ms, 24.0 ms) with corresponding gains, stereo width of 6.8 ms, and an MSE loss of 0.20101 — to shape the voice into Raphael's characteristic sound. Runs from `/opt/raphael-multimodal/tts/` using the same shared venv.

### raphael-rag (Port 8002)

The RAG API server that queries Qdrant for relevant context chunks. It lives at `/opt/raphael-rag/` with persistent vector storage in `/opt/raphael-rag/qdrant_storage/` and a cache directory at `/opt/raphael-rag/cache/`. When the LLM tier needs grounding, it calls this service, which in turn queries the local Qdrant instance on port 6333 and returns ranked context passages.

### qdrant (Port 6333)

The vector similarity database that stores document embeddings. It runs as a standalone systemd service (`qdrant.service`) and listens on port 6333. The RAG API (port 8002) is its primary client.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` (nologin shell, no home directory) with its own isolated Python venv at `/opt/raphael-mapper/venv`. It parses codebases and web structures to produce machine-readable contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a quick first-pass intent classifier that routes incoming requests to the appropriate heavier model tier (Tier-1 on the Z170N or Tier-2 on the AGX Orin) without burning GPU-heavy resources.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's documentation — including this page. Runs on port 8080.

### nfs-server (Port 2049)

Exports the NVMe storage over NFS so other homelab nodes can mount Raphael's data directories. Standard `nfs-kernel-server.service`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — the main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal/` (stt, tts, kokoro) and `/opt/raphael-rag/` (qdrant_storage, cache), all owned by user `maynard`
3. Creates a shared Python venv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`
4. Copies Kokoro ONNX model files from `/tmp/kokoro-stage/` on the control node
5. Writes the DSP parameters JSON and the STT `server.py` with the homelab vocabulary prompt
6. Generates systemd unit files for `raphael-stt`, `raphael-tts`, and `raphael-rag` — each configured as `Type=simple`, running as user `maynard`, with `Restart=always` and `RestartSec=5`, ordered `After=network.target docker.service`
7. Enables and starts all three services, then verifies health via `GET /health` on each port (up to 10 retries, 2-second delay)
8. **Decommissions** the same services from the AGX Orin node (`agx-orin`) — stopping and disabling `raphael-stt`, `raphael-tts`, and `raphael-rag` there, since they were migrated off

**`deploy_mapper.yml`** — a separate playbook for the mapper service that creates a dedicated `raphael` system user, sets up `/opt/raphael-mapper/` with its own venv, and deploys the service on port 8003.

### Systemd Unit Pattern

All Raphael sidecar services follow a uniform template:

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

Each unit runs a FastAPI app via uvicorn, binds to all interfaces on its designated port, and auto-restarts on failure after a 5-second cooldown.

### Data Flow Summary

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
raphael-router (:8085) ← intent classification ← text
         ↓
    Tier-1 / Tier-2 LLM (remote nodes)
         ↓
    raphael-rag (:8002) ← context query → qdrant (:6333)
         ↓
    raphael-tts (:8880) → audio output
```

The node's NVMe storage is also exported via NFS (port 2049), making Raphael's data accessible to other homelab nodes without direct disk access.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:47 PM EST.*
