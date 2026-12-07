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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Orin Nano," "AGX Orin," "Qdrant," "Tailscale," and other infrastructure names. The model loads at startup with `device="auto"` and `compute_type="int8"` to balance accuracy against the board's constrained memory. A `/health` endpoint reports status and the active model name.

### raphael-tts (Port 8880)

A Kokoro-82M ONNX-based text-to-speech sidecar. The model file (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) are pre-staged and copied from the ai-master node during deployment. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters — pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay chain (8.0/15.5/24.0 ms with gains 0.315/0.2163/0.1275), stereo width of 6.8 ms, and an MSE loss of 0.20101 — to shape the voice character. The service runs via `kokoro-onnx` and `onnxruntime` in the shared multimodal virtualenv.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to the LLM tier. It lives under `/opt/raphael-rag` with dedicated `qdrant_storage` and `cache` subdirectories on the NVMe. It runs as a uvicorn-served FastAPI app from its own virtualenv.

### qdrant (Port 6333)

The Qdrant vector similarity database. It stores document embeddings that the RAG API retrieves at query time. Its persistent data lives in `/opt/raphael-rag/qdrant_storage` on the NVMe drive, ensuring embeddings survive reboots.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via the `deploy_mapper.yml` Ansible playbook, it runs under a dedicated system user `raphael` (nologin shell, no home directory) with its own virtualenv at `/opt/raphael-mapper/venv`. It parses codebases and web structures to produce machine-readable contracts.

### raphael-router (Port 8085)

A fast local LLM inference endpoint running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's planned role as a tier-0 fast-triage router — a lightweight first-pass model that classifies incoming intents before routing them to heavier models on other nodes (the AGX Orin's Qwen4-35B or the Z170N's qwen2.5-coder-14b).

### nfs-server (Port 2049)

Standard NFS kernel server exporting the NVMe storage so other homelab nodes can mount Raphael's data directories over the network.

### otterwiki (Port 8080)

A lightweight wiki engine that hosts the homelab's documentation — including this page.

## Deployment & Wiring

### Ansible Playbooks

All services are deployed via Ansible playbooks in the `homelab-iac` repository:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a shared Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro model files, writes STT and TTS server code, configures systemd units, enables and starts services, then verifies health endpoints. Also decommissions the same services from the AGX Orin. |
| `deploy_mapper.yml` | `orin-nano` | Creates a dedicated `raphael` system user, sets up `/opt/raphael-mapper`, builds an isolated venv, and configures the mapper service on port 8003. |

### Systemd Unit Pattern

All Raphael services follow a uniform systemd template:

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

Each unit runs as user `maynard`, uses uvicorn to serve a FastAPI app, and auto-restarts on failure with a 5-second backoff. The `daemon_reload` flag ensures systemd picks up new unit files immediately after playbook execution.

### Directory Layout

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/raphael-multimodal/` | maynard | Root for STT and TTS sidecars |
| `/opt/raphael-multimodal/stt/` | maynard | STT server code (`server.py`) |
| `/opt/raphael-multimodal/tts/` | maynard | TTS server code |
| `/opt/raphael-multimodal/tts/kokoro/` | maynard | Kokoro ONNX model, voices, DSP config |
| `/opt/raphael-multimodal/venv/` | maynard | Shared Python venv for STT + TTS |
| `/opt/raphael-rag/` | maynard | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | maynard | Qdrant persistent vector data |
| `/opt/raphael-rag/cache/` | maynard | RAG response cache |
| `/opt/raphael-mapper/` | raphael | AST mapper install and venv |

### Data Flow

1. **Voice input** → audio arrives at **raphael-stt:8001** → transcribed text returned to caller.
2. **Context retrieval** → **raphael-rag:8002** queries **qdrant:6333** for relevant embeddings → returns context chunks to the LLM tier.
3. **Intent triage** → **raphael-router:8085** (Qwen2.5-3B) classifies incoming requests → routes to AGX Orin (deep reasoning) or Z170N (code tasks) as needed.
4. **Voice output** → **raphael-tts:8880** synthesizes speech from text using Kokoro-82M with custom DSP shaping.
5. **Code intelligence** → **raphael-mapper:8003** parses repositories and web contracts for structural understanding.
6. **Storage sharing** → **nfs-server:2049** exports NVMe data to other nodes.

### Health Verification

The migration playbook performs post-deployment health checks by hitting `http://localhost:<port>/health` on each service (STT, TTS, RAG) with up to 10 retries at 2-second intervals, ensuring all services are responsive before declaring the migration complete.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:58 PM EST.*
