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

The router runs a quantized 3B-parameter instruction-tuned model — small enough for the Orin Nano's GPU yet capable of fast intent classification and request triage.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack pairs **Qdrant** (vector database on port 6333) with a dedicated **Raphael RAG** API service (port 8002) and a **Raphael Mapper** service (port 8003) for AST repo and web contract mapping.

## Deployment & Wiring

### Playbooks

Two primary Ansible playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, and RAG sidecars |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both run with `become: true` (root privileges) against `hosts: orin-nano`.

### Directory Layout

The migration playbook creates this structure on NVMe storage:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model + voices |
| `/opt/raphael-rag/` | RAG service root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

All directories are owned by user `maynard`.

### System Dependencies

The playbook installs: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. A dedicated Python venv at `/opt/raphael-multimodal/venv` isolates the ML stack (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`, `fastapi`, `uvicorn`).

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

Current state: **zero drift**. All eight defined services are detected as running. The future role `tier-0-fast-triage-router` is planned but not yet reflected in drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for program analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **NFS** | Network File System — protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to spoken audio |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Zero drift** | All defined services match detected reality; no configuration gaps |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:08 PM EST.*
