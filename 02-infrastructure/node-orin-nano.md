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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU yet capable of fast intent classification and request triage.

### Key Software Stack

- **STT (Speech-to-Text):** `faster-whisper` with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. Includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).
- **TTS (Text-to-Speech):** `kokoro-onnx` running the Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.
- **RAG:** Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`, backed by the Raphael RAG API.
- **Mapper:** Raphael AST Repo & Web Contract Mapper deployed via dedicated Ansible playbook.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt` on the Orin Nano's NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & voices |
| `/opt/raphael-rag/` | RAG API & Qdrant storage |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### Ansible Playbooks

Two primary playbooks manage orin-nano deployment:

1. **`migrate-tier0-to-orin-nano.yml`** — Provisions the full Tier-0 sensory stack. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI, copies pre-staged Kokoro ONNX model and voice bundles, writes DSP parameters, and deploys the STT and TTS server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper specifically to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

The node reports **zero drift** — every defined service is detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.home.local`) used to reach a host. |
| **GGUF** | A quantized model file format optimized for `llama.cpp`-family inference engines. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant context from a vector database before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency compute tier — handles triage, routing, and sensory I/O before escalating to heavier tiers. |
| **Uvicorn** | A lightweight ASGI (async) HTTP server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and querying high-dimensional embeddings — the backbone of RAG systems. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:14 PM EST.*
