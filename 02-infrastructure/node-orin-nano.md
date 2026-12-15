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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to bias transcription toward project-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack is anchored by **Qdrant** as the vector database, with a dedicated `raphael-rag` API service and a `raphael-mapper` service for AST repo and web contract mapping.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory, voice, and RAG sidecar stack. Key tasks include:

- Installing system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
- Creating the directory structure under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache)
- Building an isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages
- Copying pre-staged Kokoro-82M ONNX model and voice bundles from `ai-master`
- Writing the DSP parameter file (`raphael_dsp.json`) and STT server script

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano with `become: true` (root privileges).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant HTTP API | TCP |
| 8001 | Raphael STT | TCP |
| 8002 | Raphael RAG API | TCP |
| 8003 | Raphael Mapper | TCP |
| 8080 | OtterWiki | TCP |
| 8085 | Raphael Router (LLM) | TCP |
| 8880 | Raphael TTS | TCP |

### Systemd Units

Every service runs as a dedicated systemd unit, ensuring automatic restart on failure and boot-time activation. All eight units are in `enabled` state with confirmed `running` detection — no drift between defined intent and observed reality.

### Network & Access

The node is registered in the homelab inventory with a configured IP address, SSH port, and FQDN. NFS export on port 2049 allows other nodes to mount orin-nano storage, which is critical for shared model artifacts and RAG data.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for program analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by Whisper). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (handled here by Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles routing, voice I/O, and quick triage before escalating to heavier compute. |
| **Uvicorn** | A lightweight ASGI (Asynchronous Server Gateway Interface) web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, used for semantic search in RAG. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:15 PM EST.*
