# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation (RAG).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA GPU accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over SSH at its configured IP and FQDN.

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models (Qwen2.5-3B for routing, Whisper-small for STT, Kokoro-82M for TTS) so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson Orin Nano |
| Architecture | aarch64 |
| Accelerator | NVIDIA GPU (onboard) |
| OS / Init | Linux / systemd |
| Docker | Available |

### Service Inventory

All services are defined, enabled, and confirmed running with **zero drift**:

| Service | Port | Unit |
|---|---|---|
| NFS Server | 2049 | `nfs-kernel-server.service` |
| Qdrant (vector DB) | 6333 | `qdrant.service` |
| Raphael STT | 8001 | `raphael-stt.service` |
| Raphael RAG | 8002 | `raphael-rag.service` |
| Raphael Mapper | 8003 | `raphael-mapper.service` |
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

### Loaded Models

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Key Software Dependencies

Deployed via Ansible into `/opt/raphael-multimodal` with an isolated Python venv:

- **faster-whisper** — STT engine running `small.en` model at int8 precision
- **kokoro-onnx** — TTS engine using Kokoro-82M ONNX model with custom DSP parameters
- **FastAPI / Uvicorn** — HTTP serving layer for all sidecar APIs
- **onnxruntime** — ONNX inference backend for Kokoro TTS
- **ffmpeg, libsndfile1** — Audio processing system libraries

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant sidecars |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root privileges.

### Directory Structure

The `migrate-tier0-to-orin-nano.yml` playbook creates the following layout on NVMe storage (owned by user `maynard`):

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices + DSP config
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### STT Server Details

The faster-whisper STT server (`/opt/raphael-multimodal/stt/server.py`) exposes:

- `GET /health` — returns status, node name, and model identifier
- `POST /v1/audio/transcriptions` — accepts audio file upload, returns transcription

The server includes a **homelab vocabulary prompt** to bias Whisper toward domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.), reducing transcription errors on technical vocabulary.

### TTS DSP Configuration

Kokoro TTS uses a custom `raphael_dsp.json` with mathematically fitted parameters:

- Pitch lift: 1.08
- Pre-emphasis: 0.085
- 3-tap delay with gains [0.315, 0.2163, 0.1275]
- Stereo width: 6.8 ms
- MSE loss: 0.20101

### Drift Status

Current state: **zero drift**. All eight defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but not yet active in drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio output |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with retrieved context from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — open format for AI models enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, etc.) |
| **MSE** | Mean Squared Error — metric measuring difference between predicted and actual values |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis |
| **FQDN** | Fully Qualified Domain Name — complete domain address (e.g., `host.lan.example.com`) |
| **NVMe** | Non-Volatile Memory Express — high-speed storage protocol for SSDs |
| **Venv** | Python virtual environment — isolated directory for Python packages |
| **Drift** | Difference between defined (desired) state and detected (actual) state |
| **Tier-0** | Fastest/lowest-latency processing tier — handles quick routing decisions |
| **Sensory Hub** | Node responsible for receiving raw input (voice, sensors) from the environment |
| **Q4_K_M** | 4-bit quantization scheme — compresses model weights to reduce memory while preserving quality |
| **int8** | 8-bit integer precision — quantization level balancing speed and accuracy |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:29 AM EST.*
