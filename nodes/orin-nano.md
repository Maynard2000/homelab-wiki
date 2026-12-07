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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model with domain-specific terms (Raphael, SeaweedFS, Orin Nano, AGX Orin, Tailscale, Qdrant, Proxmox, etc.) so technical jargon is transcribed accurately. The service runs from `/opt/raphael-multimodal/stt/` inside a shared Python virtualenv at `/opt/raphael-multimodal/venv`, launched via `uvicorn server:app --host 0.0.0.0 --port 8001`.

### raphael-tts (Port 8880)

A FastAPI text-to-speech sidecar using the **Kokoro-82M** ONNX model (`kokoro-v1.0.onnx` + `voices-v1.0.bin`). It applies a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay (8.0/15.5/24.0 ms with gains 0.315/0.2163/0.1275), stereo width of 6.8 ms, and an MSE loss of 0.20101. The model and voices are pre-staged from the `ai-master` node. Runs from `/opt/raphael-multimodal/tts/` in the same shared venv.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to whichever LLM tier is handling the request. It lives at `/opt/raphael-rag/` with its own cache directory at `/opt/raphael-rag/cache/`. Qdrant's persistent data is stored at `/opt/raphael-rag/qdrant_storage/`.

### qdrant (Port 6333)

The Qdrant vector similarity search engine. It stores document embeddings produced by the embedding pipeline and serves nearest-neighbor queries to `raphael-rag`. Data persists on the NVMe drive under `/opt/raphael-rag/qdrant_storage/`.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` (nologin shell, no home directory) with its own virtualenv at `/opt/raphael-mapper/venv`. It parses codebases and web structures to produce machine-readable contract maps.

### raphael-router (Port 8085)

A lightweight local LLM inference server running **Qwen2.5-3B-Instruct-Q4_K_M.gguf**. This is the node's future role as `tier-0-fast-triage-router` — a quick first-pass intent classifier that routes requests to the appropriate heavier LLM tier (tier-1 on maynard-Z170N-Gaming-5 or tier-2 on agx-orin).

### otterwiki (Port 8080)

A lightweight wiki engine that hosts the homelab's living documentation — including this page.

### nfs-server (Port 2049)

Standard NFS kernel server exporting the NVMe storage so other homelab nodes can mount Raphael's data directories over the network.

## Deployment & Wiring

### Ansible Playbooks

All services on orin-nano are deployed via Ansible playbooks in `~/homelab-iac/`:

| Playbook | What It Deploys |
|----------|----------------|
| `migrate-tier0-to-orin-nano.yml` | raphael-stt, raphael-tts, raphael-rag (and Qdrant) |
| `deploy_mapper.yml` | raphael-mapper |

The **migration playbook** is the primary deployment vehicle. It performs these steps in order:

1. **System dependencies** — installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal/{stt,tts,tts/kokoro}` and `/opt/raphael-rag/{qdrant_storage,cache}`, all owned by user `maynard`.
3. **Python venv** — creates a shared virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — copies Kokoro-82M ONNX model and voices bundle from `/tmp/kokoro-stage/` on the control node.
5. **DSP config** — writes `raphael_dsp.json` with the fitted voice parameters.
6. **Server code** — writes `server.py` for STT (and TTS/RAG) directly onto the node.
7. **Systemd units** — generates unit files at `/etc/systemd/system/` with a standard template: `Type=simple`, `User=maynard`, `Restart=always`, `RestartSec=5`, `After=network.target docker.service`.
8. **Enable & start** — runs `daemon_reload`, enables and starts all three services.
9. **Health verification** — polls `http://localhost:{port}/health` on ports 8001, 8880, and 8002 with up to 10 retries at 2-second intervals.
10. **Decommission old copies** — stops and disables the same services on `agx-orin` (the previous host for these sidecars).

The **mapper playbook** (`deploy_mapper.yml`) runs separately, creating a dedicated `raphael` system user, its own install directory at `/opt/raphael-mapper`, and an isolated virtualenv.

### Systemd Unit Template

Every service uses the same unit pattern:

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

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcribed text
                                        ↓
                              raphael-router (:8085) — triage/intent
                                        ↓
                              raphael-rag (:8002) ← queries → qdrant (:6333)
                                        ↓
                              context chunks → LLM tier (agx-orin or maynard)
                                        ↓
                              raphael-tts (:8880) → audio output
```

The Orin Nano sits at the **edge** of this pipeline: it captures audio, converts speech to text, performs fast triage routing, retrieves relevant context from its local vector store, and synthesizes responses back to speech — all on-device, with heavier reasoning offloaded to the tier-1 and tier-2 LLM nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:08 AM EST.*
