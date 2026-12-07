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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. The server includes a **homelab vocabulary prompt** — a hardcoded string of domain-specific terms (Raphael, Great Sage, SeaweedFS, Orin Nano, AGX Orin, z170n, ai-master, Tailscale, FastAPI, Uvicorn, Qdrant, Ansible, Proxmox, Docker, Jellyfin, Immich) that biases Whisper's decoder toward correct homelab terminology. A `/health` endpoint reports status, node identity, and model name.

- **Install root:** `/opt/raphael-multimodal/stt`
- **Python venv:** `/opt/raphael-multimodal/venv` (shared with TTS)
- **Key packages:** `faster-whisper`, `fastapi`, `uvicorn`, `python-multipart`, `ffmpeg`, `libsndfile1`

### raphael-tts (Port 8880)

A FastAPI server using **Kokoro-82M** — a compact ONNX text-to-speech model. The model file (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) are pre-staged and copied from the ai-master node during deployment. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters to shape the output voice:

| DSP Parameter | Value | Effect |
|---------------|-------|--------|
| `pitch_lift` | 1.08 | Slight upward pitch shift |
| `pre_emphasis` | 0.085 | High-frequency boost before synthesis |
| `taps_ms` | [8.0, 15.5, 24.0] | Multi-tap delay timing |
| `gains` | [0.315, 0.2163, 0.1275] | Per-tap amplitude scaling |
| `stereo_ms` | 6.8 | Stereo widening offset |
| `mse_loss` | 0.20101 | Fitting quality metric |

- **Install root:** `/opt/raphael-multimodal/tts`
- **Model dir:** `/opt/raphael-multimodal/tts/kokoro`
- **Key packages:** `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to whichever LLM tier is handling the request. It runs as a uvicorn-served FastAPI app from `/opt/raphael-rag`.

- **Install root:** `/opt/raphael-rag`
- **Qdrant storage:** `/opt/raphael-rag/qdrant_storage`
- **Cache:** `/opt/raphael-rag/cache`

### qdrant (Port 6333)

The Qdrant vector similarity database. Stores document embeddings on the NVMe drive at `/opt/raphael-rag/qdrant_storage`. Runs as its own systemd unit (`qdrant.service`). The RAG API on port 8002 queries this database to perform semantic retrieval.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`) that creates a dedicated system user (`raphael`), an install directory at `/opt/raphael-mapper`, and its own Python virtual environment. It parses codebases and web structures to produce machine-readable contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct** quantized to Q4_K_M GGUF format. This is the node's planned role as `tier-0-fast-triage-router` — a fast first-pass model that classifies incoming requests and routes them to the appropriate heavier tier (Tier-1 on the Z170N or Tier-2 on the AGX Orin). Currently detected and running with the model loaded.

### otterwiki (Port 8080)

A lightweight wiki engine that hosts the homelab's documentation — including this very page. Runs on port 8080.

### nfs-server (Port 2049)

Exports the Orin Nano's NVMe storage over NFS so other homelab nodes can mount Raphael's data directories. Uses the standard `nfs-kernel-server.service`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks deploy services to this node:

**`migrate-tier0-to-orin-nano.yml`** — The main deployment playbook that:

1. Installs system dependencies (`python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`
3. Builds a shared Python venv at `/opt/raphael-multimodal/venv`
4. Installs all Python packages (FastAPI, uvicorn, faster-whisper, kokoro-onnx, onnxruntime, etc.)
5. Copies pre-staged Kokoro model files from ai-master
6. Writes the DSP configuration JSON
7. Writes the STT server code with homelab vocabulary prompt
8. Generates systemd unit files for `raphael-stt`, `raphael-tts`, and `raphael-rag`
9. Enables and starts all three services
10. Verifies health endpoints with retries (10 attempts, 2-second delay)
11. **Decommissions** the same services from the AGX Orin (stops and disables them there)

**`deploy_mapper.yml`** — A separate playbook for the AST mapper that creates a dedicated `raphael` system user and isolated venv at `/opt/raphael-mapper`.

### Systemd Unit Pattern

All three core sidecar services share an identical unit template:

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

Key details:
- **User:** `maynard` (not root) for STT/TTS/RAG services
- **Restart policy:** `always` with 5-second backoff — ensures resilience
- **Dependency:** `After=network.target docker.service` — starts after networking and Docker
- **Bind:** `0.0.0.0` — listens on all interfaces, reachable at 192.168.1.116

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-router (:8085) → intent classification
                                        ↓
                              raphael-rag (:8002) → queries qdrant (:6333)
                                        ↓
                              context chunks → LLM tier (AGX Orin or Z170N)
                                        ↓
                              raphael-tts (:8880) → audio output
```

The Orin Nano acts as the **peripheral nervous system**: it handles the sensory I/O (listening and speaking), memory retrieval (RAG), and fast triage routing, while delegating deep reasoning to the heavier GPU-equipped nodes in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:21 AM EST.*
