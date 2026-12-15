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

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS model & voices |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant vector data |
| `/opt/raphael-rag/cache` | RAG cache |

### STT Server Details

The faster-whisper STT server runs model `small.en` with `int8` compute on device `auto` (GPU when available). It exposes:

- `GET /health` — health check returning node and model info
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS DSP Parameters

The Kokoro-82M TTS sidecar uses mathematically fitted DSP parameters (`raphael_dsp.json`):

| Parameter | Value |
|---|---|
| `pitch_lift` | 1.08 |
| `pre_emphasis` | 0.085 |
| `mse_loss` | 0.20101 |

### Port Summary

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

All services are managed as systemd units, enabled at boot, and confirmed running with no drift between defined intent and detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, gain). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A binary model file format used by llama.cpp for quantized large language models. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network (port 2049). |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface for SSDs. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where a language model retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, using Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, using Kokoro-82M). |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier compute. |
| **Zero drift** | The defined (intended) configuration perfectly matches the detected (actual) running state — no unauthorized changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:19 PM EST.*
