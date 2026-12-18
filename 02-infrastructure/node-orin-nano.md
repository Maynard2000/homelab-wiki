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

### Key Software Dependencies

Deployed via Ansible into `/opt/raphael-multimodal/` with an isolated Python venv:

- **faster-whisper** — STT engine running `small.en` model at int8 precision
- **kokoro-onnx** — TTS engine using Kokoro-82M ONNX model with custom DSP parameters
- **FastAPI + Uvicorn** — HTTP serving layer for all sidecar APIs
- **onnxruntime** — ONNX model inference backend
- **ffmpeg, libsndfile1** — Audio processing system libraries

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant sidecars |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates this structure on NVMe:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | Root for STT & TTS |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M model + voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### Network Ports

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

### Systemd & Drift Status

All eight services are managed as systemd units with `state: enabled`. Discovery confirms all are **running** with **zero drift** between defined intent and detected reality. The node status is `active` across defined and detected states.

### Kokoro DSP Parameters

The TTS sidecar uses a mathematically fitted DSP configuration (`raphael_dsp.json`):

- Pitch lift: 1.08
- Pre-emphasis: 0.085
- 3-tap reverb (8.0ms, 15.5ms, 24.0ms)
- Stereo width: 6.8ms
- MSE loss: 0.20101

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio |
| **RAG** | Retrieval-Augmented Generation — grounding LLM responses in retrieved documents |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — open format for ML models |
| **DSP** | Digital Signal Processing — mathematical audio manipulation |
| **MSE** | Mean Squared Error — measure of model fit quality |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **Drift** | Divergence between defined intent and detected reality |
| **Tier-0** | Fastest/lowest-latency routing layer in the pipeline |
| **Venv** | Python virtual environment — isolated dependency space |
| **NVMe** | Non-Volatile Memory Express — high-speed storage interface |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain |
| **IaC** | Infrastructure as Code — managing systems via declarative config |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:53 AM EST.*
