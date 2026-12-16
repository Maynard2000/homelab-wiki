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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime, with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening tuned for the "Great Sage" voice profile.

The RAG stack is anchored by **Qdrant** on port 6333, with the Raphael RAG API on port 8002 handling retrieval and context assembly.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS + DSP |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |
| `/opt/raphael-rag/cache` | Retrieval cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, builds the Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies the Kokoro model bundle, and writes the STT/TTS server scripts and DSP config.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (`raphael-mapper.service` on port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

### Systemd Units

Each service runs as an independent systemd unit, ensuring crash isolation and independent restart. All eight units are in `enabled` state and confirmed `running` with no drift between defined intent and detected reality.

### Network Ports Summary

| Port | Service |
|---|---|
| 2049 | NFS |
| 6333 | Qdrant |
| 8001 | Raphael STT |
| 8002 | Raphael RAG |
| 8003 | Raphael Mapper |
| 8080 | OtterWiki |
| 8085 | Raphael Router |
| 8880 | Raphael TTS |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **SSH** | Secure Shell — encrypted remote terminal access protocol. |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper model). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (Kokoro model). |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Tier-0** | The fastest, lowest-latency compute tier — handles routing, triage, and sensory I/O before escalating to heavier tiers. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:03 PM EST.*
