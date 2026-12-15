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

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Key variables:

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `rag_root` | `/opt/raphael-rag` |
| `stt_port` | 8001 |
| `tts_port` | 8880 |
| `qdrant_port` | 6333 |
| `rag_api_port` | 8002 |

The playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`.

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (service on port 8083).

### Directory Structure

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper STT server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### STT Server Details

The STT sidecar (`server.py`) runs a FastAPI app using `faster-whisper` with the `small.en` model at `int8` precision. It exposes:

- `GET /health` — health check returning node and model info
- `POST /v1/audio/transcriptions` — accepts audio file uploads, returns transcription

A homelab vocabulary prompt primes Whisper with domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.) to improve recognition accuracy.

### TTS Server Details

The TTS sidecar uses **Kokoro-82M** (ONNX format) with custom DSP parameters written to `raphael_dsp.json`:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

The model bundle (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) is pre-staged and copied from `ai-master` during deployment.

### systemd Units

All eight services run as systemd units with `state: enabled`, ensuring they start on boot. The router service on port 8085 loads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast tier-0 triage — a role currently marked as **future** in the role taxonomy but already operational at the service level.

### Network Exposure

| Port | Protocol | Purpose |
|---|---|---|
| 2049 | NFS | File sharing to other nodes |
| 6333 | HTTP | Qdrant vector DB API |
| 8001 | HTTP | STT transcription API |
| 8002 | HTTP | RAG API |
| 8003 | HTTP | AST/Web mapper |
| 8080 | HTTP | OtterWiki web UI |
| 8085 | HTTP | Router (llama-server) |
| 8880 | HTTP | TTS synthesis API |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, stereo width). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector DB before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier tiers. |
| **Uvicorn**

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:26 AM EST.*
