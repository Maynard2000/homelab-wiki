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

**`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Key variables:

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `rag_root` | `/opt/raphael-rag` |
| `stt_port` | 8001 |
| `tts_port` | 8880 |
| `qdrant_port` | 6333 |
| `rag_api_port` | 8002 |

Tasks include: installing system audio and Python dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creating the directory structure on NVMe, building an isolated Python venv, installing `faster-whisper`, `kokoro-onnx`, and FastAPI server packages, copying the pre-staged Kokoro-82M ONNX model and voices bundle, and writing DSP parameters and server scripts.

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (service on port 8003).

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper STT server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

### STT Server Details

The STT sidecar runs `faster-whisper` with model `small.en` at `int8` compute type on device `auto` (GPU when available). It exposes:

- `GET /health` — health check
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A homelab vocabulary prompt primes Whisper with domain-specific terms (Raphael, SeaweedFS, Tailscale, Qdrant, etc.) to improve recognition accuracy.

### TTS Server Details

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with custom DSP parameters written by the playbook:

| Parameter | Value |
|---|---|
| `pitch_lift` | 1.08 |
| `pre_emphasis` | 0.085 |
| `mse_loss` | 0.20101 |

These are described as "mathematically fitted Great Sage DSP parameters" — tuned for the Raphael voice character.

### Network & Access

The node is registered with SSH access via its configured IP, SSH port, and FQDN from the inventory. NFS is exported on port 2049 for file sharing with other homelab nodes. All Raphael services bind to their respective ports and are managed as systemd units with `state: enabled` ensuring persistence across reboots.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — techniques to modify audio characteristics (pitch, emphasis, reverb). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro-82M). |
| **TLA** | Three-Letter Acronym — the shorthand abbreviations used throughout infrastructure documentation. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier tiers. |
| **Tier-1** | Mid-tier compute node (`maynard-Z170N-Gaming-5`) for fast tactical inference with larger models. |
| **Tier-2** | Deep strategic tier (`agx-orin`) for the heaviest reasoning workloads and large-model inference. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings — the core of RAG retrieval. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:24 AM EST.*
