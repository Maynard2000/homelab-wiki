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

---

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

- **STT (Speech-to-Text):** `faster-whisper` running the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. A homelab vocabulary prompt primes the model for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).
- **TTS (Text-to-Speech):** `kokoro-onnx` with the Kokoro-82M ONNX model, including custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`.
- **RAG:** Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`, backed by the Raphael RAG API.
- **Mapper:** AST Repo & Web Contract Mapper deployed via dedicated Ansible playbook.

---

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS model & voices |
| `/opt/raphael-rag` | RAG API + Qdrant storage |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Ansible Playbooks

Two primary playbooks manage orin-nano deployment:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies pre-staged Kokoro ONNX model files, writes DSP parameters, and deploys the STT server script.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano with elevated privileges.

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`, `raphael-router.service`, `raphael-mapper.service`, `qdrant.service`, `otterwiki.service`, `nfs-kernel-server.service`). All units are set to `enabled` state, ensuring they start on boot.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | NFS |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses by fetching relevant context from a vector database before generating output. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled here by Kokoro-82M). |
| **Uvicorn** | A lightweight ASGI (Asynchronous Server Gateway Interface) web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Zero Drift** | A state where the operator-defined intent (`defined`) matches the machine-observed reality (`detected`) with no discrepancies. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:44 AM EST.*
