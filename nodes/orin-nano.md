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

A FastAPI server running `faster-whisper` with the `small.en` model at int8 precision. It accepts audio file uploads via `POST /v1/audio/transcriptions`, transcribes them, and returns text. A built-in homelab vocabulary prompt primes the model with domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.) to improve recognition accuracy. The service runs from `/opt/raphael-multimodal/stt/` inside a shared Python venv at `/opt/raphael-multimodal/venv`.

### raphael-tts (Port 8880)

Text-to-speech powered by **Kokoro-82M** — an ONNX-exported model (`kokoro-v1.0.onnx`) with a bundled voice bank (`voices-v1.0.bin`). A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters: pitch lift of 1.08, pre-emphasis at 0.085, a three-tap delay (8.0/15.5/24.0 ms), and stereo widening at 6.8 ms. The model files live under `/opt/raphael-multimodal/tts/kokoro/`.

### raphael-rag (Port 8002)

The RAG API server that queries the local Qdrant instance and returns relevant context chunks to whichever LLM tier is handling the request. It runs from `/opt/raphael-rag/` with its own cache directory at `/opt/raphael-rag/cache/`.

### qdrant (Port 6333)

The vector similarity database that stores document embeddings. Its persistent storage lives at `/opt/raphael-rag/qdrant_storage/` on the NVMe drive, ensuring fast ANN lookups.

### raphael-mapper (Port 8003)

An AST (Abstract Syntax Tree) repository and web contract mapper. Deployed via a dedicated Ansible playbook (`deploy_mapper.yml`), it runs under a dedicated system user `raphael` with a nologin shell. The install directory is `/opt/raphael-mapper/` with its own isolated Python venv.

### raphael-router (Port 8085)

A lightweight local LLM inference endpoint running **Qwen2.5-3B-Instruct** quantized to Q4_K_M GGUF format. This serves as the fast triage layer — quick intent classification before routing heavier work to the Tier-1 (maynard-Z170N) or Tier-2 (AGX Orin) nodes.

### otterwiki (Port 8080)

The wiki engine that hosts this homelab documentation. Lightweight and self-contained.

### nfs-server (Port 2049)

Kernel NFS server exporting the NVMe storage so other homelab nodes can mount Raphael's data directories over the network.

## Deployment & Wiring

### Ansible Playbooks

All services are deployed via Ansible from the `homelab-iac` repository:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `migrate-tier0-to-orin-nano.yml` | orin-nano | Installs system deps (ffmpeg, libsndfile1, python3-venv), creates directory structure, builds shared venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro model files, writes STT/TTS/RAG server code, configures systemd units, enables and starts services, then verifies health endpoints |
| `deploy_mapper.yml` | orin-nano | Creates system user `raphael`, sets up `/opt/raphael-mapper/`, builds isolated venv, deploys the mapper service |

### Systemd Unit Pattern

Each Python-based service follows a uniform systemd template:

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

All services run as user `maynard`, auto-restart on failure with a 5-second backoff, and bind to all interfaces.

### Health Verification

After deployment, the playbook polls each service's `/health` endpoint (ports 8001, 8880, 8002) with up to 10 retries at 2-second intervals to confirm startup.

### Migration from AGX Orin

The same playbook includes a decommission phase targeting the AGX Orin node — it stops and disables the original STT, TTS, and RAG services there (`failed_when: false` to tolerate already-removed units), completing the migration of sensory workloads to the Orin Nano.

### Data Flow Summary

```
Audio Input → raphael-stt (:8001) → text → LLM tier (via raphael-router :8085 or upstream)
                                          ↕
raphael-rag (:8002) ←→ qdrant (:6333) → context chunks → LLM
LLM response → raphael-tts (:8880) → audio output
```

The Orin Nano thus forms a complete sensory loop: listen → transcribe → retrieve context → infer → speak, with the router handling fast triage locally before escalating to heavier models on other nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:28 AM EST.*
