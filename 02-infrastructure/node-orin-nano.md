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

The Tier-0 deployment creates the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

All directories are owned by user `maynard`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** deploys the sensory and voice sidecars. It installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`. It copies pre-staged Kokoro-82M ONNX model weights and voice bundles from `ai-master`, then writes the STT server script with a homelab-specific vocabulary prompt for accurate transcription of technical terms.

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### STT Server Details

The Whisper STT server (`/opt/raphael-multimodal/stt/server.py`) runs `small.en` in `int8` compute mode with `device="auto"` for GPU acceleration. It exposes:

- `GET /health` — status check returning node name and model
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A built-in vocabulary prompt primes Whisper for homelab terms: *Raphael, Great Sage, SeaweedFS, Orin Nano, AGX Orin, z170n, ai-master, Tailscale, FastAPI, Uvicorn, Qdrant, Ansible, Proxmox, Docker, Jellyfin, Immich.*

### TTS DSP Parameters

The Kokoro TTS service uses mathematically fitted DSP parameters written to `raphael_dsp.json`:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo delay | 6.8 ms |
| MSE loss | 0.20101 |

Tap delays and gains are configured as `[8.0, 15.5, 24.0] ms` with gains `[0.315, 0.2163, 0.1275]`.

### Port Summary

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

Current status: **defined = active, detected = active, drift = none**. All eight services are confirmed running. The future role `tier-0-fast-triage-router` is already partially realized via the router service on port 8085.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, reverb) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference acceleration |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation |
| **MSE** | Mean Squared Error — a loss metric measuring audio quality deviation |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across runtimes |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with vector-searched context |
| **SSH** | Secure Shell — encrypted remote terminal access protocol |
| **STT** | Speech-to-Text — converting audio to written text (Whisper model) |
| **TTS** | Text-to-Speech — converting written text to spoken audio (Kokoro model) |
| **Venv** | Python virtual environment — an isolated package directory preventing dependency conflicts |
| **Zero drift** | State where defined intent matches detected reality with no discrepancies

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:36 AM EST.*
