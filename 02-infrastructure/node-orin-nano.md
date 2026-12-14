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

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. It installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, and FastAPI server packages.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant vector data |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Key Port Assignments

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | NFS |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG API | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### STT Server Details

The STT sidecar runs a FastAPI app using `faster-whisper` with the `small.en` model at `int8` precision. It exposes:

- `GET /health` — health check returning node and model info
- `POST /v1/audio/transcriptions` — accepts audio file uploads and returns transcriptions

A homelab vocabulary prompt is baked in to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Server Details

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. Pre-staged model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are copied from `ai-master`. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb gains tuned for the "Great Sage" voice profile.

### Systemd Integration

All eight services run as systemd units with `state: enabled`, ensuring they start on boot. The node's status is fully consistent — defined, detected, and future states all align with zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for parsing and analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text transcription |
| **TTS** | Text-to-Speech — synthesizing human-like voice audio from written text |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier tiers |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:29 PM EST.*
