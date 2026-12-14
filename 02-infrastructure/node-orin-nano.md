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

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs core packages: `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, `numpy`.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant vector data |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Key Port Assignments

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | NFS |
| 6333 | Qdrant | HTTP (REST) |
| 8001 | Raphael STT | HTTP (FastAPI) |
| 8002 | Raphael RAG | HTTP (FastAPI) |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP (llama-server) |
| 8880 | Raphael TTS | HTTP (FastAPI) |

### STT Server Details

The STT sidecar runs `faster-whisper` with the `small.en` model at `int8` precision on device `auto` (GPU-accelerated when available). It exposes:

- `GET /health` — health check returning node name and model
- `POST /v1/audio/transcriptions` — accepts audio file upload, returns transcription

A homelab vocabulary prompt is baked in to bias recognition toward domain terms: *Raphael, Great Sage, SeaweedFS, Orin Nano, AGX Orin, z170n, ai-master, Tailscale, FastAPI, Uvicorn, Qdrant, Ansible, Proxmox, Docker, Jellyfin, Immich.*

### TTS Server Details

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with ONNX runtime. The model bundle (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) is pre-staged and copied from `ai-master`. A custom DSP profile (`raphael_dsp.json`) applies tuned parameters:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

### Systemd Units

All eight services run as systemd units with `state: enabled`, ensuring they start on boot. The node's status is **active** with **zero drift** between defined intent and detected reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DSP** | Digital Signal Processing — techniques to modify audio characteristics (pitch, emphasis, stereo width). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.homelab.local`). |
| **GGUF** | A binary model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier tiers. |
| **Uvicorn** | A lightweight ASGI web server for Python, commonly paired with FastAPI for

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:19 AM EST.*
