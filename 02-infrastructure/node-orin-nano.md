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

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models — Qwen2.5-3B-Instruct for routing, Whisper-small for STT, Kokoro-82M for TTS — so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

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
| Raphael RAG API | 8002 | `raphael-rag.service` |
| Raphael Mapper | 8003 | `raphael-mapper.service` |
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

### Loaded Models

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

The router runs Qwen2.5-3B-Instruct quantized to Q4_K_M for fast, low-memory intent classification. The STT sidecar uses `faster-whisper` with the `small.en` model at int8 precision. The TTS sidecar serves Kokoro-82M via ONNX Runtime with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, three-tap reverb).

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |

All directories are owned by user `maynard` with mode `0755`. A dedicated Python virtualenv lives at `/opt/raphael-multimodal/venv` with packages including `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, and `uvicorn`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates the directory structure, builds the Python venv, installs ML packages, copies the Kokoro-82M ONNX model and voices bundle from `ai-master`, writes the DSP parameter file, and deploys the faster-whisper STT server with a homelab vocabulary prompt for accurate transcription of technical terms.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks run with `become: true` (sudo) and target `hosts: orin-nano`.

### Key Ports & Network

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

NFS on port 2049 allows other homelab nodes to mount shared storage from orin-nano. The Qdrant instance on 6333 provides the vector database for RAG retrieval. Raphael services (STT, RAG, Mapper, Router, TTS) each expose FastAPI/uvicorn endpoints with `/health` check endpoints for monitoring.

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), ensuring automatic restart on failure and boot-time activation. The `raphael-router.service` loads the Qwen2.5-3B-Instruct GGUF model directly via llama-server on port 8085.

### Drift Status

The node reports **zero drift** — all defined services are detected as running, and the future role (`tier-0-fast-triage-router`) is excluded from drift calculations per the homelab state semantics.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text using a transcription model. |
| **TTS** | Text-to-Speech — converting written text into synthesized audio output. |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories over the network as if they were local. |
| **GGUF** | A binary model file format optimized for llama.cpp inference, supporting quantization levels like Q4_K_M. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference via runtimes like ONNX Runtime. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by the Jetson Orin Nano's CPU. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `orin-nano.local`). |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure-as-code. Zero drift means everything matches. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) to shape TTS output quality. |
| **Venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **Uvicorn** | A

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:56 PM EST.*
