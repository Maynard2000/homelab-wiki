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

The router runs a quantized 3B-parameter instruct model for fast intent classification and request triage.

### STT Sidecar Details

The STT service uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab-specific vocabulary prompt to improve recognition of domain terms (Raphael, SeaweedFS, Qdrant, Tailscale, Proxmox, etc.).

### TTS Sidecar Details

The TTS service runs **Kokoro-82M** via ONNX Runtime. It uses a custom DSP parameter file (`raphael_dsp.json`) with tuned pitch lift (1.08), pre-emphasis, and multi-tap delay gains to produce a distinctive voice profile. The model and voice bundle are pre-staged from `ai-master` and deployed to `/opt/raphael-multimodal/tts/kokoro/`.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`), creates the directory structure, sets up an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI/Uvicorn, then copies model artifacts and writes server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

### Port Map

| Port | Protocol | Service |
|---|---|---|
| 2049 | NFS | File sharing |
| 6333 | HTTP | Qdrant vector DB |
| 8001 | HTTP | Raphael STT (Whisper) |
| 8002 | HTTP | Raphael RAG API |
| 8003 | HTTP | Raphael Mapper |
| 8080 | HTTP | OtterWiki |
| 8085 | HTTP | Raphael Router (LLM) |
| 8880 | HTTP | Raphael TTS (Kokoro) |

### Systemd & Drift Status

All eight services are managed as systemd units with `state: enabled`. Discovery confirms all are running. The node reports **drift: none** — defined intent matches detected reality exactly.

### Network Identity

The node is registered in the homelab inventory with a configured IP address, SSH port, and FQDN. It is accessible via SSH for management and Ansible automation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, emphasis, delay). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Uvicorn** | A fast ASGI server for Python, commonly paired with FastAPI for serving ML endpoints. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Drift** | The difference between defined intent (what should be running) and detected reality (what is actually running). Zero drift = perfect alignment. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage and sensory I/O before escalating to heavier compute. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:06 AM EST.*
