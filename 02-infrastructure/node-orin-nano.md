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

The STT sidecar runs **faster-whisper** (`small.en`, int8 quantised) inside a dedicated Python venv at `/opt/raphael-multimodal/venv`. The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with a custom DSP profile (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb for a tuned voice character. Both are served via **FastAPI/Uvicorn**.

The RAG stack is anchored by **Qdrant** (port 6333) with local storage at `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API (port 8002) and Raphael Mapper (port 8003) sit on top, providing retrieval and AST/web-contract mapping capabilities.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant sidecars |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (sudo).

### Directory Layout

```
/opt/raphael-multimodal/
├── venv/              # Python virtualenv (STT + TTS)
├── stt/               # faster-whisper server
└── tts/
    └── kokoro/        # Kokoro-82M ONNX model + voices + DSP
/opt/raphael-rag/
├── qdrant_storage/    # Qdrant vector data
└── cache/             # RAG cache
```

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

**Drift: none.** All eight defined services are detected as running. The future role `tier-0-fast-triage-router` is planned but not yet active in drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — synthesising spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector DB before an LLM generates a response |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across frameworks |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, etc.) |
| **Drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles quick routing and sensory tasks |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`) |
| **Qdrant** | A vector database optimised for storing and searching embeddings used in RAG |
| **Uvicorn** | A lightweight ASGI HTTP server for Python, commonly paired with FastAPI |
| **ASGI** | Asynchronous Server Gateway Interface — Python's async web server standard |
| **int8** | 8-bit integer quantisation — compressing model weights to reduce memory and speed inference |
| **GGUF** | A model file format used by llama.cpp for quantised LLM inference |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:49 PM EST.*
