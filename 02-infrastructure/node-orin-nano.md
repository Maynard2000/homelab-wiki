# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Directory Layout

The deployment playbook establishes the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI/Uvicorn, then copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### Key Deployment Details

- **Python venv**: Isolated at `/opt/raphael-multimodal/venv` to avoid system Python conflicts.
- **STT model**: `small.en` Whisper variant, running with `int8` compute type and `device="auto"` for GPU acceleration.
- **TTS DSP**: Custom `raphael_dsp.json` with mathematically fitted parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb).
- **Homelab vocabulary prompt**: [STT](/glossary#stt) server includes a custom prompt biasing recognition toward homelab-specific terms (Raphael, [SeaweedFS](/glossary#seaweedfs), Tailscale, Proxmox, etc.).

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

Defined state: **active**. Detected state: **active**. [Drift](/glossary#drift): **none**. All eight services are confirmed running and match their systemd unit definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper does this here). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro-82M does this here). |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape voice output. |
| **NFS** | Network File System — a protocol allowing one machine to mount directories from another over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `orin-nano.home.lab`). |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **GPU** | Graphics Processing Unit — a parallel processor used here for AI inference acceleration. |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained ML models that runs across multiple frameworks. |
| **Qdrant** | A purpose-built vector database optimized for fast similarity search over embeddings. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used by the Mapper for code analysis. |
| **Drift** | The difference between declared configuration (defined) and actual running state (detected). Zero drift = perfect alignment. |
| **Tier-0** | The fastest, lightest processing tier — handles quick routing and sensory tasks before escalating to heavier nodes. |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Uvicorn** | A fast ASGI web server for Python, used to serve FastAPI applications. |
| **GGUF** | A quantized model file format optimized for CPU/GPU inference with llama.cpp-based servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:09 PM EST.*
