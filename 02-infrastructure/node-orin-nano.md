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

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The ONNX model and voice bundle are pre-staged from `ai-master` and deployed to `/opt/raphael-multimodal/tts/kokoro`.

The RAG stack stores vectors in **Qdrant** at `/opt/raphael-rag/qdrant_storage` with a companion cache directory.

## Deployment & Wiring

### Directory Layout

All Tier-0 services deploy under two root directories on NVMe:

| Root | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT, TTS, shared venv |
| `/opt/raphael-rag` | RAG API, Qdrant storage, cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies the Kokoro model bundle, and writes the STT/TTS server scripts and DSP config.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano (service on port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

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

The node reports **zero drift** — all eight defined services are detected as running, and the loaded model on port 8085 matches the expected `Qwen2.5-3B-Instruct-Q4_K_M.gguf`. The future role `tier-0-fast-triage-router` is planned but not yet active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) applied here to the TTS voice output. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.homelab.local`) used to reach the node on the network. |
| **GGUF** | A quantized model file format optimized for `llama.cpp` inference, storing weights and metadata in a single file. |
| **NFS** | Network File System — a protocol allowing remote machines to mount directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference (used by Kokoro TTS). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text (handled here by faster-whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled here by Kokoro-82M). |
| **Venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **Zero Drift** | A state where all defined/intended services match what is actually running on the machine — no missing or unexpected services. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:13 AM EST.*
