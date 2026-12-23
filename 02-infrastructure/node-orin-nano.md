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
| Raphael RAG | 8002 | `raphael-rag.service` |
| Raphael Mapper | 8003 | `raphael-mapper.service` |
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

### Loaded Models

The router service currently holds one model in memory:

- **Port 8085** → `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` compute type, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The [TTS](/glossary#tts) sidecar uses **Kokoro-82M** in [ONNX](/glossary#onnx) format with custom [DSP](/glossary#dsp) parameters (pitch lift, pre-emphasis, multi-tap delay, stereo widening) tuned for the Raphael voice profile.

The RAG stack pairs **Qdrant** (vector database on port 6333) with the **raphael-rag** API service (port 8002), backed by local NVMe storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All [Tier-0](/glossary#tier-0) services deploy under two root directories on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT, TTS, venv, Kokoro models |
| `/opt/raphael-rag/` | RAG API, Qdrant storage, cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full sensory stack: installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, builds an isolated Python venv, installs faster-whisper and kokoro-onnx packages, copies the Kokoro-82M ONNX model and voice bundle, writes DSP parameters, and deploys the STT and TTS FastAPI servers.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano, targeting the `raphael-mapper` unit on port 8003.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

The node reports **zero drift** — every defined service is detected and running. The `tier-0-fast-triage-router` role remains in `future` status and is excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, equalization) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.homelab.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **GPU** | Graphics Processing Unit — a parallel processor used for accelerating AI/ML workloads. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across multiple frameworks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before generating a response, improving accuracy. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (also called ASR). |
| **systemd** | The init system and service manager on most modern Linux distributions; manages startup, restarts, and logging of services. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **aarch64** | The 64-bit ARM architecture, used by Apple Silicon, Jetson devices, and many servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:10 PM EST.*
