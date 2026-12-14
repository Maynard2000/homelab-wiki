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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on edge hardware.

### Directory Layout

The deploy playbook establishes the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` hosts the ML inference stack:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, compute type: `int8`)
- **kokoro-onnx** + **onnxruntime** — Kokoro-82M TTS via ONNX
- **FastAPI** + **Uvicorn** — async HTTP serving
- **soundfile**, **numpy** — audio I/O and numerical ops

System dependencies installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### TTS DSP Tuning

The Kokoro TTS sidecar uses a custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted values:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

Three-tap filter at 8.0, 15.5, and 24.0 ms with gains 0.315, 0.2163, and 0.1275.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system packages, creates directory structure, builds the Python venv, copies Kokoro model artifacts from `ai-master`, and writes server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003).

Both playbooks run with `become: true` (sudo) and target `hosts: orin-nano`.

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

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node's status block confirms **drift: none** — defined intent matches detected reality exactly.

### Pipeline Position

orin-nano is the **entry point** of the Raphael request pipeline:

1. Voice input arrives → STT (port 8001) transcribes via Whisper-small
2. Router (port 8085) triages with Qwen2.5-3B for fast intent classification
3. RAG (port 8002) retrieves context from Qdrant (port 6333)
4. Heavy reasoning is forwarded to tier-1 (`maynard`) or tier-2 (`agx-orin`)
5. TTS (port 8880) synthesizes the response via Kokoro-82M

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, filters, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **MSE** | Mean Squared Error — a loss metric measuring average squared difference between predicted and actual values |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant context from a vector DB before generating a response |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:47 PM EST.*
