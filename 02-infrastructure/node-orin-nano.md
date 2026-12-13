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

The router runs Qwen2.5-3B as a fast-triage LLM, classifying incoming requests before forwarding heavier workloads to tier-1 or tier-2 nodes.

### Key Software Stack

- **STT**: `faster-whisper` with `small.en` model, int8 quantization, served via FastAPI/Uvicorn
- **TTS**: `kokoro-onnx` (Kokoro-82M ONNX model) with custom DSP parameters (`raphael_dsp.json`)
- **RAG**: Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`
- **Mapper**: AST repo & web contract mapper (deployed via `deploy_mapper.yml`)

---

## Deployment & Wiring

### Directory Structure

All Tier-0 services are rooted under `/opt/raphael-multimodal` on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS + models |
| `/opt/raphael-rag` | RAG API + Qdrant storage |
| `/opt/raphael-rag/cache` | RAG cache layer |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Full Tier-0 deployment: installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree, builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`, copies pre-staged Kokoro ONNX models and voice bundles, writes DSP parameters, and deploys the STT server with a homelab vocabulary prompt.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Network Ports Summary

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

All services run as systemd units with `state: enabled`, ensuring automatic restart on boot. The node's SSH port is configured via inventory variables for remote access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, reverb, emphasis) applied to TTS output |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **RAG** | Retrieval-Augmented Generation — combining a vector DB lookup with LLM generation for grounded answers |
| **STT** | Speech-to-Text — converting audio input into written text (Whisper model) |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro model) |
| **TLA** | Three-Letter Acronym — shorthand formed from initial letters of a phrase |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system conflicts |
| **Zero Drift** | State where defined intent matches detected reality exactly — no configuration divergence |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:52 PM EST.*
