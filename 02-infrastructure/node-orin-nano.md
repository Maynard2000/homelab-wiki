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

- **faster-whisper** — STT engine running `small.en` model at int8 precision
- **kokoro-onnx** — TTS engine using Kokoro-82M ONNX model
- **FastAPI + Uvicorn** — HTTP serving layer for all sidecar APIs
- **onnxruntime** — ONNX inference backend for Kokoro TTS

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** deploys the full Tier-0 sensory stack:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
2. Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`
3. Builds the Python venv and installs ML packages
4. Copies pre-staged Kokoro-82M ONNX model and voice bundles
5. Writes DSP parameter tuning (`raphael_dsp.json`) with fitted pitch/pre-emphasis values
6. Deploys the faster-whisper STT server with homelab vocabulary prompt

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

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

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model + voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant data persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### Drift Status

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, gain) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **STT** | Speech-to-Text — converting audio input into written text (Whisper model) |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (Kokoro model) |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system-wide conflicts |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory I/O before escalating to heavier tiers |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:57 AM EST.*
