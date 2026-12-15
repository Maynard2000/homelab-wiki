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

- **`migrate-tier0-to-orin-nano.yml`** — Deploys Tier-0 sensory, voice, and RAG sidecars. Installs system audio and Python dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI server packages.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M ONNX model & voices |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant vector persistence |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Key Deployment Details

- **STT Server** (`port 8001`): Runs `faster-whisper` with the `small.en` model at `int8` precision. Includes a homelab vocabulary prompt for domain-specific transcription accuracy. Exposes `/health` and `/v1/audio/transcriptions` endpoints via FastAPI/Uvicorn.
- **TTS Server** (`port 8880`): Serves Kokoro-82M ONNX model with custom DSP parameters (`raphael_dsp.json`) including pitch lift, pre-emphasis, and multi-tap gain settings tuned for the "Great Sage" voice profile.
- **RAG API** (`port 8002`): Backed by Qdrant on port 6333 for vector storage.
- **Router** (`port 8085`): Runs Qwen2.5-3B-Instruct quantized to Q4_K_M for fast triage routing decisions.
- **NFS Server** (`port 2049`): Provides network file sharing for the homelab.
- **OtterWiki** (`port 8080`): Wiki service for documentation.

### Port Map Summary

| Port | Service |
|---|---|
| 2049 | NFS |
| 6333 | Qdrant |
| 8001 | Raphael STT |
| 8002 | Raphael RAG |
| 8003 | Raphael Mapper |
| 8080 | OtterWiki |
| 8085 | Raphael Router |
| 8880 | Raphael TTS |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, gain) to shape voice output. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.homelab.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Q4_K_M** | A quantization scheme (4-bit K-quant, medium) that reduces model size while preserving reasonable quality. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled here by Kokoro-82M). |
| **Uvicorn** | A fast ASGI server for Python, commonly used to serve FastAPI applications. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Zero drift** | A state where the defined (intended) configuration perfectly matches the detected (actual) running state — no discrepancies. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:54 AM EST.*
