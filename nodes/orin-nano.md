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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A custom homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox." The service runs under user `maynard` from `/opt/raphael-multimodal/stt` using a shared Python venv at `/opt/raphael-multimodal/venv`. Uvicorn binds to `0.0.0.0:8001`. A `/health` endpoint returns node identity and model name for verification.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to whichever LLM tier is handling the request. It runs from `/opt/raphael-rag` with its own venv, also under user `maynard`. Qdrant's persistent storage lives at `/opt/raphael-rag/qdrant_storage` with a cache directory alongside it. The service is deployed by the same `migrate-tier0-to-orin-nano.yml` playbook that provisions STT and TTS.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` (nologin shell, no home directory) from `/opt/raphael-mapper`. The playbook creates an isolated Python venv inside the install directory. This service parses codebases and web structures to build machine-readable contracts that feed into Raphael's reasoning pipeline.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** — a quantized 3-billion-parameter model. This serves as the planned tier-0 fast-triage router: a quick first-pass classifier that can route incoming requests to the appropriate heavier model tier (tier-1 on the Z170N or tier-2 on the AGX Orin) without burning expensive GPU cycles on simple intent detection.

### qdrant (Port 6333)

The Qdrant vector similarity database. It stores high-dimensional embeddings generated from documents, code, and conversation history. When the RAG API receives a query, it converts the query to an embedding, sends it to Qdrant, and receives the most similar stored chunks back. Qdrant runs as its own systemd unit (`qdrant.service`) and persists data on the NVMe drive.

### nfs-server (Port 2049)

Standard NFS kernel server exporting directories from the NVMe drive. This allows other homelab nodes (AGX Orin, Z170N, ai-master) to mount Raphael's data stores — particularly the Qdrant storage and shared model files — over the gigabit Ethernet link.

### otterwiki (Port 8080)

A lightweight wiki engine serving the homelab's living documentation. This is the service that renders the very page you are reading. It runs on port 8080 and is managed by its own systemd unit.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Installs system deps (ffmpeg, libsndfile1, python3-venv), creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a shared venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro-82M ONNX model and voice bundles, writes DSP parameters, writes STT server code, configures systemd units, enables and starts services, then verifies health endpoints with retries |
| `deploy_mapper.yml` | `orin-nano` | Creates system user `raphael`, creates `/opt/raphael-mapper`, builds isolated venv, deploys the mapper service |

### Systemd Unit Template

All Tier-0 services (STT, TTS, RAG) share a common unit template generated by the migration playbook:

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

Key behaviors: services auto-restart after 5 seconds on failure, run as user `maynard`, and start after networking and Docker are available.

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-router (:8085) — intent classification
                                        ↓
                              raphael-rag (:8002) ← queries → qdrant (:6333)
                                        ↓
                              context chunks → tier-1/tier-2 LLM
```

The migration playbook also **decommissioned** the old STT, TTS, and RAG sidecars from the AGX Orin node, stopping and disabling those services there to avoid duplication.

### Health Verification

After deployment, the playbook polls each service's `/health` endpoint on localhost with up to 10 retries at 2-second intervals, ensuring all services are responsive before declaring success.

### Directory Layout

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/raphael-multimodal/` | maynard | Root for STT and TTS sidecars |
| `/opt/raphael-multimodal/stt/` | maynard | STT server code |
| `/opt/raphael-multimodal/tts/` | maynard | TTS server code |
| `/opt/raphael-multimodal/tts/kokoro/` | maynard | Kokoro-82M ONNX model, voices, DSP params |
| `/opt/raphael-multimodal/venv/` | maynard | Shared Python venv for STT/TTS |
| `/opt/raphael-rag/` | maynard | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | maynard | Qdrant persistent vector data |
| `/opt/raphael-rag/cache/` | maynard | RAG cache directory |
| `/opt/raphael-mapper/` | raphael | AST mapper install and venv |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:22 UTC.*
