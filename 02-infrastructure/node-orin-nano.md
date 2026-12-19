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

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack is anchored by **Qdrant** as the vector database, with a dedicated Raphael RAG API and a Web Contract Mapper service for AST-based codebase indexing.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root-level operations.

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates the following structure on NVMe:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

### System Dependencies

The playbook installs: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. A dedicated Python virtual environment at `/opt/raphael-multimodal/venv` isolates the ML stack (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, `numpy`).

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

Current state: **zero drift**. All eight defined services are detected as running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and indexing. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network. |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text (here, via Kokoro-82M). |
| **Uvicorn** | A lightweight ASGI server for Python, commonly paired with FastAPI for serving ML APIs. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Zero Drift** | State where all defined/intended services match observed reality exactly — no missing or extra services. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:26 PM EST.*
