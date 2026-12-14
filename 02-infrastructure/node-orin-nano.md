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

The router runs Qwen2.5-3B quantized to Q4_K_M — a small, fast instruct model suitable for intent classification and fast triage at the edge.

### STT Sidecar

The STT service (`raphael-stt`, port 8001) runs a **faster-whisper** server using the `small.en` model at `int8` precision with `device="auto"` (GPU-accelerated when available). It exposes:

- `GET /health` — liveness probe returning node and model info.
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint accepting audio file uploads.

A homelab vocabulary prompt is baked in to bias recognition toward project-specific terms (Raphael, SeaweedFS, Tailscale, Qdrant, Proxmox, etc.).

### TTS Sidecar

The TTS service (`raphael-tts`, port 8880) runs **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. The model bundle (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) is pre-staged and copied from the control node. A custom DSP profile (`raphael_dsp.json`) applies tuned pitch lift, pre-emphasis, and multi-tap reverb to shape the voice output.

### RAG & Vector Store

Qdrant runs on port 6333 as the local vector database. The `raphael-rag` service (port 8002) provides the RAG API layer, with persistent storage under `/opt/raphael-rag/qdrant_storage` and a cache directory at `/opt/raphael-rag/cache`.

### Mapper

The `raphael-mapper` service (port 8003) handles AST repo and web contract mapping, deployed via a dedicated Ansible playbook (`deploy_mapper.yml`).

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Full Tier-0 deployment: installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds an isolated Python venv, installs ML packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`), copies the Kokoro model bundle, writes DSP parameters, and deploys the STT server script.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper specifically to orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model + DSP |
| `/opt/raphael-multimodal/venv/` | Python virtualenv |
| `/opt/raphael-rag/` | RAG service root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache |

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

The node reports **zero drift** — all eight defined services are detected and running. The `tier-0-fast-triage-router` role is listed as future/planned and is excluded from drift calculations per the homelab state semantics.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector store. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here,

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:18 AM EST.*
