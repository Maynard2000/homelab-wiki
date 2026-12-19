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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. The TTS sidecar runs **Kokoro-82M** in ONNX format with a custom DSP parameter set (`raphael_dsp.json`) tuned for pitch lift, pre-emphasis, and stereo width. A homelab vocabulary prompt is baked into the STT server to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant sidecars |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root privileges.

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates the following structure on NVMe storage:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` houses all ML dependencies: `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `Uvicorn`, `soundfile`, and `numpy`. System packages installed include `ffmpeg`, `libsndfile1`, `python3-venv`, and `python3-pip`.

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

The node reports **zero drift** — all eight defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but not yet active; however, the `raphael-router` service on port 8085 is already running with the Qwen2.5-3B model loaded, suggesting the triage-router role is in early deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generating |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, stereo) |
| **NVMe** | Non-Volatile Memory Express — high-speed storage protocol for SSDs |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier compute |
| **Vector DB** | A database optimized for storing and querying high-dimensional embeddings (used in RAG for semantic search) |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks |
| **systemd** | The init system and service manager on Linux — controls which services start at boot and stay running |
| **aarch64** | 64-bit ARM architecture — the CPU instruction set used by the Jetson Orin Nano |
| **Uvicorn** | A fast ASGI web server for Python — serves FastAPI applications |
| **ASGI** | Asynchronous Server Gateway Interface — Python's async web server standard (successor to WSGI) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:34 PM EST.*
