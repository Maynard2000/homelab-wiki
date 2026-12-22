# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized small language model optimized for fast intent classification and request triage at the edge.

### Directory Layout

The deployment playbook establishes the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### STT Server Details

The faster-whisper STT sidecar runs `small.en` in INT8 precision with `device="auto"` for GPU acceleration. It includes a **homelab vocabulary prompt** that primes the model with domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.) to improve transcription accuracy for infrastructure jargon.

### TTS Server Details

The Kokoro-82M TTS sidecar uses ONNX Runtime for inference. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters:

- **Pitch lift**: 1.08
- **Pre-emphasis**: 0.085
- **Multi-tap delay**: 3 taps at 8.0/15.5/24.0 ms
- **Stereo width**: 6.8 ms
- **MSE loss**: 0.20101

These parameters shape the voice character of the "Great Sage" persona.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`, then copies pre-staged Kokoro model files and writes server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano with `become: true` (root privileges).

### Python Environment

All ML sidecars run inside a dedicated virtualenv at `/opt/raphael-multimodal/venv`, owned by user `maynard`. This isolates dependencies from system Python and ensures reproducible deployments.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

### Drift Status

The node reports **zero drift** — all defined services are detected as running, and no unplanned services are observed. The `future` state lists `high-speed-router` as a planned enhancement, indicating the router role is actively being refined.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, grounding outputs in factual data. |
| **STT** | Speech-to-Text — converting audio input into written text, typically using models like Whisper. |
| **TTS** | Text-to-Speech — converting written text into synthesized audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can mount and access them remotely. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `orin-nano.home.lan`), including both hostname and domain. |
| **aarch64** | The 64-bit ARM processor architecture, used in mobile devices, embedded systems, and NVIDIA Jetson boards. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for ML inference and training. |
| **Docker** | A platform for running applications in isolated containers, packaging software with its dependencies. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages startup, shutdown, and service lifecycle. |
| **INT8** | 8-bit integer quantization — reducing model precision from 32-bit floats to 8-bit integers to save memory and speed up inference with minimal quality loss. |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference with

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:28 AM EST.*
