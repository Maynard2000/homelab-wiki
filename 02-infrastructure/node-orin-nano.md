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

Deployed via Ansible into an isolated Python venv at `/opt/raphael-multimodal/venv`:

- **faster-whisper** — Whisper `small.en` model for speech-to-text (int8 quantized, device auto)
- **kokoro-onnx** — Kokoro-82M ONNX model for text-to-speech
- **FastAPI + Uvicorn** — async HTTP serving for all sidecar APIs
- **onnxruntime** — ONNX model inference runtime
- **ffmpeg, libsndfile1** — audio processing system libraries

## Deployment & Wiring

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache |

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system packages, creates the directory tree, sets up the Python venv, copies the Kokoro-82M ONNX model and voices bundle from `ai-master`, writes DSP tuning parameters (`raphael_dsp.json`), and deploys the faster-whisper STT server with a homelab vocabulary prompt for accurate transcription of domain-specific terms.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

### STT Server Details

The STT sidecar (`server.py`) exposes:

- `GET /health` — health check returning node name and model
- `POST /v1/audio/transcriptions` — accepts audio file uploads, transcribes using Whisper `small.en`

A built-in **homelab vocabulary prompt** primes the model with domain terms (Raphael, SeaweedFS, Tailscale, Qdrant, Proxmox, etc.) to improve transcription accuracy.

### TTS DSP Parameters

Kokoro-82M is tuned with mathematically fitted DSP parameters written to `raphael_dsp.json`:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

Three-tap reverb configured at 8.0, 15.5, and 24.0 ms with gains 0.315, 0.2163, and 0.1275.

### Network Ports Summary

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

### Drift Status

**Drift: none.** All eight defined services are detected and running. The node status is `active` across defined and detected states, with the future state targeting `high-speed-router`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient LLM inference |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation |
| **LLM** | Large Language Model — AI models capable of text generation and reasoning |
| **MSE** | Mean Squared Error — a metric measuring model output quality; lower is better |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before answering |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **Venv** | Python virtual environment —

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:45 PM EST.*
