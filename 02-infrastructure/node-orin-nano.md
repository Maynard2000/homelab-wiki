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

### STT Pipeline

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab-specific vocabulary prompt to improve recognition of domain terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

### TTS Pipeline

Text-to-speech runs **Kokoro-82M** via ONNX Runtime with a custom DSP parameter set (`raphael_dsp.json`) tuned for pitch lift, pre-emphasis, and stereo width. The model and voice bundle are pre-staged and deployed via Ansible.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant sidecars |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root privileges.

### Directory Structure

The Tier-0 deployment creates the following layout on NVMe:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper server (`server.py`) |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | Embedding cache |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` holds all ML dependencies: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`. System packages installed include `ffmpeg`, `libsndfile1`, `python3-venv`, and `python3-pip`.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant HTTP API | TCP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG API | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router (LLM) | HTTP |
| 8880 | Raphael TTS | HTTP |

### Drift Status

Current state: **zero drift**. All eight defined services are detected as running. The `future` role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text using models like Kokoro |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different frameworks and hardware |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, stereo width) |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface for SSDs, faster than SATA |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means the node matches its spec exactly |
| **Tier-0** | The fastest, lowest-latency layer of the Raphael pipeline — handles routing and sensory I/O before heavier reasoning tiers |
| **Venv** | Python virtual environment — an isolated directory holding a Python installation and packages, preventing dependency conflicts |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `orin-nano.homelab.local`) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **INT8** | 8-bit integer quantization — reducing model precision from 16/32-bit floats to 8-bit integers for faster inference with minimal quality loss |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:40 AM EST.*
