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

---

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

The Raphael Router runs Qwen2.5-3B as a fast triage model, classifying incoming requests before forwarding heavier workloads to tier-1 or tier-2 nodes.

### Software Stack

The STT and TTS sidecars run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`, installed via Ansible with the following key packages:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, int8 quantization)
- **kokoro-onnx** — Kokoro-82M TTS engine with ONNX runtime
- **FastAPI + Uvicorn** — async HTTP servers for both sidecars

The RAG stack lives at `/opt/raphael-rag/` with dedicated `qdrant_storage` and `cache` subdirectories.

---

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
2. Creates directory structure under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`
3. Builds the Python venv and installs ML packages
4. Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`)
5. Writes DSP parameters (`raphael_dsp.json`) with fitted pitch, pre-emphasis, and reverb taps
6. Deploys the faster-whisper STT server with a homelab vocabulary prompt for domain-specific recognition

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (port 8003).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node reports **zero drift** between defined and detected service states, confirming reliable boot-time activation.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-rag/` | RAG API + Qdrant storage |

All directories are owned by user `maynard` with mode `0755` (dirs) or `0644` (files).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper model) |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (Kokoro-82M model) |
| **Venv** | Python Virtual Environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts |
| **Vector DB** | Vector Database (Qdrant) — stores embeddings as high-dimensional vectors for semantic similarity search |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:30 AM EST.*
