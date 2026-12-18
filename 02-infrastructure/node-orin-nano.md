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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime, with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, multi-tap delay, and stereo widening tuned for the "Great Sage" voice character.

The RAG stack is anchored by **Qdrant** as the vector database, with a dedicated `raphael-rag` API service and a `raphael-mapper` service for AST repo and web contract mapping.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag` on the node's NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |
| `/opt/raphael-rag/cache` | RAG cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full sensory stack: installs system dependencies (ffmpeg, libsndfile1), creates the directory structure, sets up an isolated Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro-82M ONNX model and voices bundle, writes the DSP parameters, and deploys the STT and TTS FastAPI servers.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

The node reports **zero drift** — all eight defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but not yet active; the `raphael-router` service on port 8085 with Qwen2.5-3B is already operational and loaded, suggesting this role is in final activation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for program analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, delay) to shape voice output. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference; the `Q4_K_M` suffix indicates 4-bit quantization with K-quant medium grouping. |
| **NFS** | Network File System — a protocol allowing remote machines to mount and access files over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via faster-whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Zero Drift** | A state where all defined/intended services match exactly what is detected running on the machine — no missing or extra services. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:06 PM EST.*
