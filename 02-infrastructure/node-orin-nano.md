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
| 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf |

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.). The TTS sidecar uses **Kokoro-82M** via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services deploy under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS + ONNX model |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB persistence |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree, builds the Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`, copies the Kokoro-82M ONNX model and voices bundle from `ai-master`, writes DSP parameters, and deploys the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano (service on port 8003).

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

The node reports **zero drift** — all eight defined services are detected as running, and the loaded model on port 8085 matches the expected Qwen2.5-3B-Instruct quantized GGUF. The future role `tier-0-fast-triage-router` is planned but not yet active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference; smaller files run faster on edge hardware. |
| **NFS** | Network File System — a protocol allowing remote file access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro-82M). |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Zero Drift** | A state where all defined/intended services match what is actually running on the machine — no missing or unexpected services. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:19 AM EST.*
