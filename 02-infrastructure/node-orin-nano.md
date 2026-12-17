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

The router runs a quantized Qwen2.5-3B instruct model for fast triage decisions. The STT sidecar uses `faster-whisper` with the `small.en` model at `int8` precision, pre-loaded with a homelab vocabulary prompt covering key terms like Raphael, SeaweedFS, Qdrant, and Tailscale. The TTS sidecar uses Kokoro-82M via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — the main Tier-0 deployment playbook. It:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
2. Creates the directory structure under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache)
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv`
4. Installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, and audio libraries
5. Copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`
6. Writes DSP parameter JSON (`raphael_dsp.json`) with fitted reverb and pitch settings
7. Deploys the STT server (`server.py`) with homelab vocabulary prompt baked in

**`deploy_mapper.yml`** — deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS sidecar root |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model + voices |
| `/opt/raphael-rag/` | RAG API + Qdrant storage |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |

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

All services run as systemd units owned by user `maynard`. The node is registered in `profile_infra.yaml` with its endpoint details (IP, SSH port, FQDN) sourced from the homelab inventory.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper) |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (here, via Kokoro-82M) |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage and sensory tasks before escalating to heavier nodes |
| **Zero drift** | All defined services match detected reality — no configuration gaps or unexpected changes |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:40 AM EST.*
