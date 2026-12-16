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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU memory budget yet capable of fast intent classification and request triage.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, Proxmox, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the Great Sage voice profile.

The RAG stack pairs a **Qdrant** vector database instance with the `raphael-rag` API service, storing embeddings in `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under two root directories on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT, TTS, venv |
| `/opt/raphael-rag/` | RAG API, Qdrant storage, cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1), creates the directory structure, builds an isolated Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies the Kokoro-82M ONNX model and voices bundle, writes DSP parameters, and deploys the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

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

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — grounding LLM responses in a local vector database of documents |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — open format for ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, reverb, emphasis) |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **NVMe** | Non-Volatile Memory Express — high-speed storage interface |
| **Venv** | Python virtual environment — isolated package space per project |
| **Drift** | Difference between defined (intended) state and detected (actual) state |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline (edge routing/triage) |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **GGUF** | File format for llama.cpp quantized models |
| **INT8** | 8-bit integer quantization — reduces model size/speed tradeoff |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:28 AM EST.*
