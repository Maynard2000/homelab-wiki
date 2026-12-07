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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. The server is seeded with a homelab vocabulary prompt so that proper nouns like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox" are transcribed correctly rather than phonetically mangled. A `/health` endpoint reports node identity and model name for monitoring.

### raphael-tts (Port 8880)

A FastAPI server using the **Kokoro-82M** ONNX model (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) to synthesize speech. It applies a custom DSP chain defined in `raphael_dsp.json` — pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay (8.0/15.5/24.0 ms with gains 0.315/0.2163/0.1275), and a 6.8 ms stereo widening pass. These parameters were mathematically fitted (MSE loss 0.20101) to give Raphael's voice a distinct character.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance (port 6333) for semantically relevant context chunks. It sits between the LLM tiers and the vector store — when a prompt arrives, the RAG API retrieves top-k matching passages and injects them as context before forwarding to the inference tier.

### qdrant (Port 6333)

A standalone Qdrant vector database instance. Its storage lives at `/opt/raphael-rag/qdrant_storage` on the NVMe drive. It holds the embeddings that the RAG API queries.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` with its own virtual environment at `/opt/raphael-mapper/venv`. It parses codebases and web structures to produce machine-readable contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference endpoint running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the future tier-0 fast-triage router — a small model fast enough to classify intent and route requests to the appropriate heavier tier (tier-1 on maynard-Z170N or tier-2 on agx-orin) without round-tripping to a large model.

### otterwiki (Port 8080)

The wiki engine that hosts this documentation site.

### nfs-server (Port 2049)

Kernel NFS server exporting the NVMe storage so other homelab nodes can mount Raphael's data directories over the network.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision this node:

**`migrate-tier0-to-orin-nano.yml`** — the main deployment playbook. It:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal` (STT, TTS, Kokoro model) and `/opt/raphael-rag` (Qdrant storage, cache)
3. Builds a shared Python venv at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`
4. Copies pre-staged Kokoro ONNX model files from `ai-master`
5. Writes the DSP parameters JSON and the STT server script
6. Generates systemd unit files for `raphael-stt`, `raphael-tts`, and `raphael-rag` — each running as user `maynard`, executing `uvicorn server:app --host 0.0.0.0 --port <port>` with `Restart=always` and `RestartSec=5`
7. Enables and starts all three services, then health-checks each `/health` endpoint (10 retries, 2-second delay)
8. Decommissions the old STT/TTS/RAG services from the AGX Orin node

**`deploy_mapper.yml`** — a separate playbook for the AST mapper. It creates a dedicated system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with its own venv, and deploys the mapper service on port 8003.

### Systemd Unit Pattern

All Python-based services follow the same unit template:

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

Each unit depends on `network.target` and `docker.service` (for Qdrant), runs as the `maynard` user, and auto-restarts on failure after a 5-second cooldown.

### Data Flow Summary

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-rag (:8002) ←→ qdrant (:6333)
                                        ↓
                              context-enriched prompt
                                        ↓
                              raphael-router (:8085) — triage
                                        ↓
                              tier-1 (maynard) or tier-2 (agx-orin)
                                        ↓
                              raphael-tts (:8880) → audio output
```

The Orin Nano is the entry and exit point for the voice pipeline: it listens, transcribes, retrieves context, routes to the appropriate LLM tier, and synthesizes the response back into speech — all on a single compact board with 8 ARM cores and an Orin GPU.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:42 AM EST.*
