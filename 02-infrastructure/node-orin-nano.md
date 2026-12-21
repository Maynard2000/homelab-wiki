# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on the Jetson's constrained GPU. This is the only model loaded on orin-nano; heavier models are offloaded to tier-1 (`qwen2.5-coder-7b` on `maynard-Z170N-Gaming-5`) and tier-2 (`Qwen4-35B-A3B` on `agx-orin`).

### Directory Layout

The deployment playbook establishes the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree, builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI/Uvicorn, then copies the pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`. It also writes the DSP parameter file (`raphael_dsp.json`) with mathematically fitted pitch-lift, pre-emphasis, and reverb tap settings.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (`raphael-mapper`, port 8003) to orin-nano with `become: true`.

### Key Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | NFS |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP (FastAPI) |
| 8002 | Raphael RAG | HTTP (FastAPI) |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP (llama-server) |
| 8880 | Raphael TTS | HTTP (FastAPI) |

### STT Server Details

The Whisper STT sidecar (`server.py`) loads `small.en` with `device="auto"` and `compute_type="int8"` for GPU-accelerated inference. It exposes:

- `GET /health` — returns node identity and model name
- `POST /v1/audio/transcriptions` — accepts audio file uploads, transcribes using a homelab-specific vocabulary prompt that primes Whisper for terms like "Raphael", "SeaweedFS", "Qdrant", "Tailscale", and other infrastructure jargon.

### TTS Pipeline

Kokoro-82M runs via `kokoro-onnx` with ONNX Runtime. The DSP post-processing chain applies:

- Pitch lift of 1.08×
- Pre-emphasis at 0.085
- Three-tap reverb (8.0 ms, 15.5 ms, 24.0 ms) with gains 0.315, 0.2163, 0.1275
- Stereo width at 6.8 ms
- MSE loss target: 0.20101

### Systemd & Drift Status

Every service is managed as a systemd unit with `state: enabled`. The drift calculation reports **none** — all defined services are detected as running, and no future services are pending. The node's status is `active` across defined, detected, and future dimensions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — post-processing of audio (pitch, reverb, emphasis) to shape TTS output. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/Ansible rather than manual setup. |
| **MSE** | Mean Squared Error — a loss metric measuring DSP parameter fit quality. |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:20 AM EST.*
