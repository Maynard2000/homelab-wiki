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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on edge hardware.

### Directory Layout

The Tier-0 deployment creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`, then copies pre-staged Kokoro-82M ONNX model files and writes the DSP parameter JSON.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

### STT Server Details

The Whisper STT server (`server.py`) runs `small.en` in `int8` compute mode with `device="auto"`, enabling GPU acceleration when available. It exposes:

- `GET /health` — returns node identity and model name
- `POST /v1/audio/transcriptions` — accepts audio file uploads, returns transcription

A built-in homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS DSP Parameters

The Kokoro-82M TTS sidecar uses mathematically fitted DSP parameters written to `raphael_dsp.json`:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Taps (ms) | 8.0, 15.5, 24.0 |
| Gains | 0.315, 0.2163, 0.1275 |
| Stereo width (ms) | 6.8 |
| MSE loss | 0.20101 |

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

Per `profile_infra.yaml`, orin-nano reports **drift: none**. All eight defined services are detected as running, and the future role `tier-0-fast-triage-router` is already operational via the router service on port 8085.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, etc.) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A file format for quantized large language models used with llama.cpp |
| **IaC** | Infrastructure as Code — managing servers through declarative config files |
| **MSE** | Mean Squared Error — a measure of how well a model's output matches the target |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with fetched reference data |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **Venv** | Python Virtual Environment — an isolated Python package installation |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline (edge triage) |
| **Tier-1** | Mid-tier inference node handling tactical reasoning |
| **Tier-2** | Deep strategic reasoning node with large model capacity |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:52 PM EST.*
