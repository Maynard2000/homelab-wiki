# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) [init](/glossary#init) with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast inference on edge hardware. The [STT](/glossary#stt) sidecar uses **Whisper small.en** (int8 quantized) with a homelab vocabulary prompt that primes the model for domain-specific terms like "Raphael," "SeaweedFS," "[Tailscale](/glossary#tailscale)," and "Proxmox."

### Directory Layout

The deployment playbook creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | Retrieval cache |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system audio and Python dependencies (ffmpeg, libsndfile1, python3-venv), creates an isolated Python venv, installs faster-whisper and kokoro-onnx packages, copies the pre-staged Kokoro-82M ONNX model and voices bundle from ai-master, and writes the STT/TTS server scripts with FastAPI/Uvicorn endpoints.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### Key Ports & Endpoints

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

### TTS DSP Configuration

The Kokoro TTS sidecar uses a custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted values: pitch lift of 1.08, pre-emphasis at 0.085, a three-tap reverb (8.0/15.5/24.0 ms), and stereo width of 6.8 ms. The MSE loss of 0.20101 indicates the tuning target was achieved.

### Drift Status

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations until activated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **NFS** | Network File System — a protocol for accessing files over a network as if they were local |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents |
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **GPU** | Graphics Processing Unit — a parallel processor used for AI inference acceleration |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface for SSDs |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio signals |
| **MSE** | Mean Squared Error — a metric measuring how close predicted values are to targets |
| **Drift** | The difference between defined (intended) state and detected (actual) state |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline hierarchy |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:36 PM EST.*
