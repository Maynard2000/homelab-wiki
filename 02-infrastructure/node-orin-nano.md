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

The router runs Qwen2.5-3B quantized at Q4_K_M — a small enough footprint for the Orin Nano's GPU while still capable of fast intent classification and request triage.

### Key Software Dependencies

The STT and TTS sidecars run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`. Core packages include:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, int8 compute)
- **kokoro-onnx** — Kokoro-82M TTS engine via ONNX Runtime
- **FastAPI + Uvicorn** — async HTTP servers for all Raphael sidecars
- **ffmpeg, libsndfile1** — audio codec and I/O libraries

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up the Python venv, installs STT/TTS packages, copies the Kokoro-82M ONNX model and voice bundle, writes DSP parameters, and deploys the faster-whisper STT server with a homelab-specific vocabulary prompt.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + DSP config |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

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

### Systemd & Drift Status

All eight services are managed as systemd units with `state: enabled`. Discovery confirms all are running — drift is **none**. The node's status is fully aligned between defined intent and detected reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, reverb taps) to shape TTS output. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **STT** | Speech-to-Text — converting audio input into written text (handled here by faster-whisper). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text (handled here by Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles triage, voice I/O, and routing before escalating to heavier tiers. |
| **Uvicorn** | A lightweight ASGI HTTP server for Python — serves FastAPI applications. |
| **Venv** | Python virtual environment — an isolated package directory preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and querying high-dimensional embeddings (here, Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:27 AM EST.*
