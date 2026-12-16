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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU memory budget yet capable of fast intent classification and request triage.

### STT & TTS Sidecars

The STT sidecar (`raphael-stt`, port 8001) runs **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar (`raphael-tts`, port 8880) runs **Kokoro-82M** via ONNX Runtime. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce the "Great Sage" voice profile.

Both sidecars share an isolated Python virtualenv at `/opt/raphael-multimodal/venv` with dependencies including `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, and `uvicorn`.

### RAG & Vector Storage

Qdrant runs as a standalone systemd service on port 6333, with persistent storage at `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API (port 8002) and Raphael Mapper (port 8003) consume this vector store for retrieval-augmented generation and AST/web-contract mapping respectively.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (root escalation).

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP
├── venv/         # Shared Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

All directories are owned by user `maynard` with mode `0755`.

### Key Ports Summary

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

The node reports **zero drift** — all eight defined services are detected as running, and the loaded model on port 8085 matches the expected `Qwen2.5-3B-Instruct-Q4_K_M.gguf`. The future role `tier-0-fast-triage-router` is planned but not yet reflected in drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for program analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output voice characteristics. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.home.local`) used to reach the node on the network. |
| **GGUF** | A quantized model file format optimized for `llama.cpp` inference, storing weights and metadata in a single file. |
| **NFS** | Network File System — a protocol allowing remote machines to mount and access files over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference via runtimes like `onnxruntime`. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — the process of converting audio (voice input) into written text, handled here by faster-whisper. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output, handled here by Kokoro-82M. |
| **Venv** | Python Virtual Environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts between projects. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:59 AM EST.*
