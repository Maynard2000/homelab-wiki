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

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** (ONNX format) with custom DSP parameters tuned for the "Great Sage" voice profile — including pitch lift, pre-emphasis, multi-tap delay, and stereo widening.

The RAG stack is anchored by **Qdrant** as the vector database, with a dedicated `raphael-rag` API service and a `raphael-mapper` service for AST repo and web contract mapping.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** deploys the Tier-0 sensory, voice, and RAG sidecars. It:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag` on NVMe storage
3. Builds an isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`, and FastAPI server packages
4. Copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`
5. Writes the DSP parameter file (`raphael_dsp.json`) and STT/RAG server scripts

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper specifically.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-multimodal/venv/` | Python virtualenv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant data |
| `/opt/raphael-rag/cache/` | RAG cache |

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

### Drift Status

The node reports **zero drift** — all defined services are detected and running. The `future` role `tier-0-fast-triage-router` is planned but excluded from drift calculations. The router service on port 8085 is already detected and running with the Qwen2.5-3B model loaded, indicating the tier-0 routing capability is operational ahead of formal role promotion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, delay) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol allowing remote file access over the network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses by fetching relevant context from a vector database before generating |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by Whisper) |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled here by Kokoro-82M) |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Zero Drift** | A state where all defined/intended services match what is actually running on the machine — no gaps, no extras |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:09 PM EST.*
