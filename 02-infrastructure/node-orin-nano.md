# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

The router model is a quantized 3B-parameter instruct model served via llama-server, chosen for fast token throughput on the Jetson's GPU. The STT sidecar uses `faster-whisper` with the `small.en` model at `int8` precision. The TTS sidecar runs Kokoro-82M via ONNX Runtime with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, three-tap reverb).

### Directory Layout

Key paths provisioned by [Ansible](/glossary#ansible) on the NVMe drive:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M ONNX model |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system audio/Python dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`uvicorn`, copies the pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`, writes the STT server (`server.py`) with a homelab vocabulary prompt, and deploys the TTS server with fitted DSP parameters.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks run with `become: true` (sudo) and target `hosts: orin-nano`.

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

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The status block confirms `drift: none` — defined intent matches detected reality across all eight services.

### STT Server Details

The [STT](/glossary#stt) sidecar exposes two endpoints:

- `GET /health` — returns status, node name, and model identifier.
- `POST /v1/audio/transcriptions` — accepts audio file uploads, transcribes using `faster-whisper` with `small.en` at `int8` compute type, and includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI acceleration |
| **NFS** | Network File System — protocol for sharing directories over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models |
| **RAG** | Retrieval-Augmented Generation — technique combining LLMs with vector DB lookups |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **aarch64** | 64-bit ARM architecture — the CPU instruction set used by Jetson devices |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **Tier-0** | The fastest, lowest-latency processing tier — handles routing and sensory I/O |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:43 AM EST.*
