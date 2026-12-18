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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** (ONNX format) with custom DSP parameters tuned for the "Great Sage" voice profile — including pitch lift (1.08), pre-emphasis (0.085), and a three-tap delay configuration with specific gain values.

The RAG stack is anchored by **Qdrant** as the vector database, with a dedicated Raphael RAG API service handling retrieval logic.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG). Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, installs system dependencies (ffmpeg, libsndfile1), and stages the Kokoro-82M ONNX model and voices bundle.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + DSP |
| `/opt/raphael-multimodal/venv/` | Python virtualenv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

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

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generating |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, delay) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **Q4_K_M** | A 4-bit quantization scheme balancing model size and quality |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **SoC** | System on a Chip — an integrated circuit combining all computing components on a single board |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:08 AM EST.*
