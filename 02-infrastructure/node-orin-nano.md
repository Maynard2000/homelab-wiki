# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation (RAG).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over SSH at its configured IP and FQDN.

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

| Service | Port | Model |
|---|---|---|
| Raphael Router | 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Key Software Dependencies

Deployed via Ansible into `/opt/raphael-multimodal/`:

- **Python venv** with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, `numpy`
- **System packages**: `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`
- **Kokoro-82M ONNX model** (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) with custom DSP parameters (`raphael_dsp.json`)

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies, creates the directory structure, builds the Python venv, copies the Kokoro model bundle, writes the STT server with a homelab vocabulary prompt, and configures the RAG sidecar.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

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

All services run as systemd units with `state: enabled`, ensuring they start on boot. The STT and TTS sidecars are FastAPI applications served via `uvicorn` inside the isolated Python venv at `/opt/raphael-multimodal/venv/`.

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

All eight defined services are confirmed running. The node is fully in sync with its declared intent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generating |
| **RAG (memory-rag-host)** | The node that stores and serves the vector database powering RAG lookups |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, reverb) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across platforms |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **Q4_K_M** | A 4-bit quantization scheme balancing model size and quality |
| **Drift** | The gap between what is declared (intent) and what is actually running (reality) |
| **Tier-0** | The fastest, lowest-latency layer of the pipeline — handles quick routing and sensory tasks |
| **Sensory hub** | The node responsible for receiving raw input (voice, sensors) and converting it to usable data |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Uvicorn** | A fast ASGI web server for running Python web applications |
| **ASGI** | Asynchronous Server Gateway Interface — the async Python web standard |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:36 AM EST.*
