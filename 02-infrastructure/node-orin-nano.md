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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The model and voice bundle are pre-staged and copied from the control node.

The RAG stack is anchored by **Qdrant** on port 6333 with local storage at `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API (port 8002) and Mapper (port 8003) provide retrieval and web-contract-mapping services.

The router service on port 8085 runs Qwen2.5-3B for fast triage — classifying incoming requests before forwarding heavier workloads to tier-1/tier-2 nodes.

## Deployment & Wiring

### Directory Layout

All Tier-0 services deploy under two root directories on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT, TTS, shared venv |
| `/opt/raphael-rag/` | RAG API, Qdrant storage, cache |

A dedicated Python virtualenv at `/opt/raphael-multimodal/venv` isolates all ML dependencies (faster-whisper, kokoro-onnx, onnxruntime, FastAPI, uvicorn).

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system audio/Python dependencies (`ffmpeg`, `libsndfile1`), creates directory structure, builds the venv, installs ML packages, copies Kokoro model files, writes DSP parameters, and deploys the STT and TTS FastAPI servers.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for privileged operations.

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

Current state: **zero drift**. All eight defined services are detected as running. The node's status is `active` across defined and detected dimensions. The future role `tier-0-fast-triage-router` is already partially realized via the router service running Qwen2.5-3B.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with relevant documents fetched from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical audio effects (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — portable format for running ML models across hardware |
| **AST** | Abstract Syntax Tree — structured representation of source code used for mapping |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **NVMe** | Non-Volatile Memory Express — high-speed storage interface |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-0** | The fastest, lowest-latency layer — handles quick triage before escalating |
| **Venv** | Python virtual environment — isolated package directory preventing dependency conflicts |
| **Uvicorn** | ASGI web server that runs Python async web applications |
| **GGUF** | File format for quantized LLM models used with llama.cpp |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:23 PM EST.*
