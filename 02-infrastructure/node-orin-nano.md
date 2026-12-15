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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs faster-whisper/kokoro-onnx/FastAPI packages, copies the Kokoro model bundle, and writes the STT/TTS server scripts.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Systemd Units

Each service runs as an independent systemd unit (`raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`, `raphael-router.service`, `raphael-mapper.service`, `qdrant.service`, `otterwiki.service`, `nfs-kernel-server.service`). All are set to `enabled` state, ensuring they start on boot.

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

### Drift Status

Current status: **zero drift**. All defined services are detected as running. The `tier-0-fast-triage-router` role is listed as future/planned and excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, reverb, emphasis) applied to TTS output |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting audio input into written text (handled by Whisper here) |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (handled by Kokoro here) |
| **Uvicorn** | A fast ASGI server for Python, used to serve FastAPI applications |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Vector DB** | Vector Database (Qdrant) — stores embeddings for semantic similarity search, enabling RAG retrieval |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:58 AM EST.*
