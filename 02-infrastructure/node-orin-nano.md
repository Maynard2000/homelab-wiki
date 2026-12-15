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

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. It installs system audio and Python dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`), creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`uvicorn`.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache |

### Key Deployment Details

- **STT server** (`port 8001`): Runs `faster-whisper` with the `small.en` model at `int8` precision. Includes a homelab vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). Exposes `/health` and `/v1/audio/transcriptions` endpoints via FastAPI.
- **TTS server** (`port 8880`): Uses Kokoro-82M ONNX model with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb).
- **Router** (`port 8085`): Serves `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast triage routing.
- **Qdrant** (`port 6333`): Vector database for RAG retrieval, with persistent storage at `/opt/raphael-rag/qdrant_storage/`.
- **NFS Server** (`port 2049`): Provides network file sharing for the homelab.
- All playbooks run with `become: true` and files are owned by user `maynard`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — audio manipulation techniques like pitch shifting, reverb, and pre-emphasis applied to TTS output. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.homelab.local`) used to reach a host. |
| **GGUF** | A binary model format optimized for `llama.cpp` inference, supporting quantized weights (e.g., Q4_K_M). |
| **NFS** | Network File System — a protocol for sharing files over a network, served here on port 2049. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM generation with vector-database retrieval to ground responses in known data. |
| **STT** | Speech-to-Text — converting audio input into written text, handled here by Whisper-small. |
| **TTS** | Text-to-Speech — converting written text into spoken audio, handled here by Kokoro-82M. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage and routing before escalating to heavier tiers. |
| **Sensory Hub** | The node responsible for ingesting raw sensory input (voice, text) and performing initial processing. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. Zero drift means perfect alignment. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:51 PM EST.*
