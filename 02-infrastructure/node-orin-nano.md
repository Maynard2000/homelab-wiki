# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models — Qwen2.5-3B-Instruct for routing, Whisper-small for STT, Kokoro-82M for TTS — so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized small language model optimized for fast triage and intent classification at the edge.

### Directory Layout

The [Tier-0](/glossary#tier-0) deployment creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### STT Configuration

The faster-whisper STT server uses the `small.en` model with `int8` compute type and `device="auto"` for GPU acceleration. A homelab vocabulary prompt primes the model for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Configuration

Kokoro-82M runs via ONNX Runtime with a custom DSP parameter set (`raphael_dsp.json`) tuned for the Great Sage voice profile:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, and `FastAPI`/`Uvicorn`, copies pre-staged Kokoro ONNX model files, and writes server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks target `hosts: orin-nano` with `become: true` for privileged operations.

### Python Environment

A dedicated virtual environment at `/opt/raphael-multimodal/venv` isolates all ML dependencies. Key packages:

- `fastapi` + `uvicorn[standard]` — ASGI web framework
- `faster-whisper` — Optimized Whisper inference
- `kokoro-onnx` + `onnxruntime` — TTS engine
- `soundfile` + `numpy` — Audio I/O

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

The node reports **zero drift** — all defined services are detected as running, and the future role (`tier-0-fast-triage-router`) remains planned but not yet active in the future-state tracking.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM answers with retrieved context from a vector database |
| **RAG API** | The HTTP service that orchestrates document retrieval and LLM prompting |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ASGI** | Asynchronous Server Gateway Interface — Python web server spec for async frameworks |
| **ONNX** | Open Neural Network Exchange — open format for ML models that enables cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **MSE** | Mean Squared Error — a loss metric measuring how close output is to target |
| **INT8** | 8-bit integer quantization — compressing model weights to reduce memory and speed inference |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **Q4_K_M** | A specific GGUF quantization level (4-bit, medium quality) balancing size vs. accuracy |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by Jetson devices |
| **Drift** | Discrepancy between defined (desired) state and detected (

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:41 AM EST.*
