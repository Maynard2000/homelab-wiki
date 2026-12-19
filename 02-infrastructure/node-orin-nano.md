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

The router runs a quantized 3B-parameter instruction-tuned model — small enough for the Orin Nano's GPU to serve with low latency, yet capable of fast intent classification and request triage.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime, with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb for a tuned voice profile.

The RAG stack is anchored by **Qdrant** on port 6333, with the Raphael RAG API on port 8002 and the AST Repo & Web Contract Mapper on port 8003.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack:

- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
- Creates directory structure under `/opt/raphael-multimodal` (STT, TTS) and `/opt/raphael-rag` (Qdrant storage, cache)
- Builds an isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI
- Copies pre-staged Kokoro-82M ONNX model and voice bundles from `ai-master`
- Writes the STT server (`server.py`) and TTS server with DSP config
- Runs as user `maynard` with `become: true`

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano, also targeting `hosts: orin-nano` with `become: true`.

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

All eight services are managed as systemd units with `state: enabled`. Discovery confirms all are **running** — drift is **none**. The node's status is fully aligned between defined intent and detected reality.

### Network Identity

The node is registered in the homelab inventory with a configured IP address, SSH port, and FQDN. NFS export on port 2049 allows other nodes to mount shared storage from orin-nano's NVMe.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.homelab.local`) used to reach a host. |
| **GGUF** | A quantized model file format optimized for llama.cpp-based inference servers. |
| **NFS** | Network File System — a protocol allowing remote machines to mount directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, runnable across diverse hardware via ONNX Runtime. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant context from a vector database before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via faster-whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage and routing before escalating to heavier compute. |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (here, Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:23 PM EST.*
