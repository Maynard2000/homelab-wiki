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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model with domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.) to improve recognition accuracy. The service runs under user `maynard` from `/opt/raphael-multimodal/stt` using a shared Python venv at `/opt/raphael-multimodal/venv`.

### raphael-tts (Port 8880)

Text-to-speech synthesis powered by **Kokoro-82M** — an ONNX-exported model (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) running via `onnxruntime`. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters: pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay (8.0/15.5/24.0 ms with gains 0.315/0.2163/0.1275), and stereo widening at 6.8 ms. The model and voices are pre-staged on `ai-master` and copied to `/opt/raphael-multimodal/tts/kokoro` during deployment.

### raphael-rag (Port 8002)

The RAG API server that queries Qdrant (port 6333) for relevant context chunks. It lives at `/opt/raphael-rag` with persistent vector storage in `/opt/raphael-rag/qdrant_storage` and a cache directory at `/opt/raphael-rag/cache`. When the LLM tier needs grounding, it calls this service, which retrieves semantically similar passages and returns them as context.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` (nologin shell) from `/opt/raphael-mapper` with its own isolated Python venv. It parses codebases and web structures to build navigable contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference endpoint running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the future tier-0 fast-triage router — a small, fast model that can classify intent and route requests to the appropriate heavier model (tier-1 on maynard-Z170N or tier-2 on AGX Orin) without the latency of a full-size model.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's living documentation — including this page. Runs as a systemd service on port 8080.

### qdrant (Port 6333)

The Qdrant vector similarity database. Stores document embeddings that the RAG API queries at inference time. Runs as its own systemd unit with data persisted on the NVMe drive.

### nfs-server (Port 2049)

Exports the Orin Nano's NVMe storage over NFS so other homelab nodes can mount Raphael's data directories remotely.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Installs system deps (ffmpeg, libsndfile1, python3-venv), creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a shared Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro model files, writes STT/TTS/RAG server code, generates systemd units, enables and starts services, then verifies health endpoints |
| `deploy_mapper.yml` | `orin-nano` | Creates system user `raphael`, sets up `/opt/raphael-mapper` with its own venv, deploys the AST mapper service |

The migration playbook also includes a **decommission phase** targeting `agx-orin` — it stops and disables the STT, TTS, and RAG services on the AGX Orin after confirming they're healthy on the Orin Nano, completing the offload.

### Systemd Unit Pattern

All three core sidecars (STT, TTS, RAG) share an identical unit template:

```ini
[Unit]
Description=<service description>
After=network.target docker.service
[Service]
Type=simple
User=maynard
WorkingDirectory=<service dir>
ExecStart=<venv>/bin/uvicorn server:app --host 0.0.0.0 --port <port>
Restart=always
RestartSec=5
[Install]
WantedBy=multi-user.target
```

Each runs as user `maynard`, starts after networking and Docker, auto-restarts on failure with a 5-second backoff, and binds to all interfaces.

### Health Verification

After deployment, the playbook polls `http://localhost:<port>/health` on ports 8001, 8880, and 8002 with up to 10 retries at 2-second intervals, ensuring all services are responsive before declaring success.

### Data Flow Summary

```
Audio Input → raphael-stt (8001) → transcribed text → LLM tier
LLM tier → raphael-rag (8002) → queries qdrant (6333) → context chunks → LLM tier
LLM response → raphael-tts (8880) → audio output
raphael-router (8085) → fast intent classification → routes to tier-1 or tier-2
```

The Orin Nano thus sits at the edge of the pipeline: it converts speech to text, provides memory retrieval, synthesizes voice responses, and can quickly triage incoming requests — all on compact ARM hardware with GPU acceleration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:35 AM EST.*
