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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.). The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile. The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro ONNX model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, sets up the Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies the Kokoro-82M ONNX model and voices bundle from ai-master, writes DSP parameters, and deploys the STT and TTS server scripts.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### System Dependencies

The playbook installs: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via apt. Python packages are installed into an isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### Port Map Summary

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

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but not yet active; however, the router service on port 8085 is already running with Qwen2.5-3B loaded, suggesting this role is in early deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generating |
| **RAG (memory-rag-host)** | The node that stores and serves the vector database powering RAG lookups |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for program analysis |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `orin-nano.homelab.local`) |
| **Drift** | The difference between declared configuration (defined) and actual running state (detected); zero drift means perfect alignment |
| **Tier-0** | The fastest, lowest-latency layer of the Raphael pipeline — handles quick routing and sensory tasks before escalating to heavier compute |
| **Tier-1** | Mid-weight inference layer (maynard-Z170N-Gaming-5) for tactical reasoning |
| **Tier-2** | Deep strategic reasoning layer (agx-orin) for large-model workloads |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Uvicorn** | A fast ASGI (async Python) web server used to serve FastAPI applications |
| **ASGI** | Asynchronous Server Gateway Interface — the async successor to WSGI for Python web servers |
| **Q4_K_M** | A 4-bit quantization format for

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:41 PM EST.*
