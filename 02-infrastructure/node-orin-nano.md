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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab-specific vocabulary prompt to improve transcription accuracy for technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime, with a custom DSP parameter set (`raphael_dsp.json`) containing pitch lift, pre-emphasis, multi-tap delay gains, and stereo width tuned for the "Great Sage" voice profile.

The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage` and a cache directory at `/opt/raphael-rag/cache`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services deploy under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full sensory stack: installs system dependencies (ffmpeg, libsndfile1), creates the directory structure, builds the Python venv, installs faster-whisper/kokoro-onnx/onnxruntime, copies pre-staged Kokoro ONNX model files, writes DSP parameters, and deploys the STT and TTS FastAPI servers.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

**Drift: none.** All eight defined services are detected as running. The node is fully aligned with its declared intent in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, delay). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol allowing remote file access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses by fetching relevant context from a vector database before generating. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro-82M). |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Vector DB** | Vector Database — a database optimized for storing and querying high-dimensional embeddings (here, Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:12 PM EST.*
