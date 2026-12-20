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

The STT sidecar runs **faster-whisper** (`small.en`, int8 quantised) inside an isolated Python venv at `/opt/raphael-multimodal/venv`. The TTS sidecar uses **Kokoro-82M** via ONNX Runtime (`kokoro-onnx`), with a custom DSP profile (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb to shape the voice character. Both sidecars are served via **FastAPI** + **Uvicorn**.

The RAG service (`raphael-rag`) anchors on **Qdrant** for vector storage at `/opt/raphael-rag/qdrant_storage`. The mapper service (`raphael-mapper`) handles AST repo and web contract mapping.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # isolated Python venv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### Ansible Playbooks

Two primary playbooks deploy orin-nano services:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true`. The migration playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree, builds the Python venv, installs pip packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`), and copies pre-staged Kokoro model files from `ai-master`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### Drift Status

The node reports **zero drift** — all eight defined services are detected and running. The `tier-0-fast-triage-router` role is listed as future/planned and excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantised model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant context from a vector database before answering. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Uvicorn** | A lightweight ASGI web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **Zero Drift** | All defined services match detected reality; no configuration gaps or stale entries. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:23 PM EST.*
