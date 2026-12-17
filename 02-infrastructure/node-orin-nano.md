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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, the lightweight model responsible for fast intent classification and request triage before forwarding heavier workloads upstream.

### Directory Layout

The Tier-0 deployment creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M ONNX model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant persistent data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

A dedicated virtualenv at `/opt/raphael-multimodal/venv` isolates the STT and TTS dependencies from system Python. Key packages installed:

- **faster-whisper** — optimized Whisper inference
- **kokoro-onnx** — Kokoro-82M TTS via ONNX Runtime
- **FastAPI + Uvicorn** — async HTTP serving
- **soundfile, numpy** — audio I/O and DSP

The STT server loads `small.en` with `compute_type="int8"` and includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, Proxmox, etc.).

### TTS DSP Configuration

The Kokoro TTS sidecar uses a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters:

- Pitch lift: 1.08
- Pre-emphasis: 0.085
- Three-tap reverb (8.0ms, 15.5ms, 24.0ms) with gains 0.315, 0.2163, 0.1275
- Stereo width: 6.8ms
- MSE loss target: 0.20101

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, builds the Python venv, copies the Kokoro ONNX model and voices bundle from ai-master, writes DSP parameters, and deploys the FastAPI server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano. Targets `hosts: orin-nano` with `become: true`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| NFS | 2049 | TCP/UDP |
| Qdrant | 6333 | HTTP |
| Raphael STT | 8001 | HTTP |
| Raphael RAG | 8002 | HTTP |
| Raphael Mapper | 8003 | HTTP |
| OtterWiki | 8080 | HTTP |
| Raphael Router | 8085 | HTTP |
| Raphael TTS | 8880 | HTTP |

### Systemd Integration

All eight services run as systemd units with `state: enabled`, ensuring they start on boot and are managed via `systemctl`. The drift status is **none** — defined services match detected running services exactly.

### Network Access

The node is registered with an IP address, SSH port, and FQDN in the homelab inventory (`inventory.json`). All Ansible playbooks target it by hostname `orin-nano` with privilege escalation (`become: true`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **IaC** | Infrastructure as Code — managing servers via declarative config files and automation |
| **MSE** | Mean Squared Error — a loss metric measuring difference between predicted and target values |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across runtimes |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with vector-searched context |
| **STT** | Speech-to-Text — converting audio input into transcribed text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency processing layer; handles routing and sensory I/O |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:11 AM EST.*
