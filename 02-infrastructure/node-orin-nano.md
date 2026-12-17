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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. The TTS sidecar uses **Kokoro-82M** in ONNX format with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). The RAG stack is anchored by **Qdrant** as the vector database. A homelab-specific vocabulary prompt is baked into the STT server to improve transcription accuracy for technical terms like *Raphael*, *SeaweedFS*, *Tailscale*, and *Proxmox*.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, installs system audio dependencies (`ffmpeg`, `libsndfile1`), and copies pre-staged Kokoro-82M ONNX model files from `ai-master`.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant data persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### Drift Status

The node reports **zero drift** — all eight defined services are detected as running, and the future role (`tier-0-fast-triage-router`) is excluded from drift calculations per the `state_semantics` policy in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.homelab.local`) used to reach a host on the network. |
| **GGUF** | A binary model file format optimized for `llama.cpp`-based inference, supporting quantized weights for efficient GPU/CPU execution. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other nodes can mount and read/write them. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference (e.g., Kokoro-82M running via `onnxruntime`). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant context from a vector database before generating output. |
| **SSH** | Secure Shell — an encrypted protocol for remote command-line access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by faster-whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (handled here by Kokoro-82M). |
| **Venv** | Python Virtual Environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts between projects. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:41 PM EST.*
