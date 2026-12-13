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

---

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

The Raphael Router runs Qwen2.5-3B-Instruct quantized to Q4_K_M, providing fast local triage and intent classification without round-tripping to tier-1 or tier-2 nodes.

### Directory Layout (from deploy playbooks)

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant persistence |
| `/opt/raphael-rag/cache` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

---

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`).
2. Creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`.
3. Builds an isolated Python venv and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, and supporting libraries.
4. Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from `ai-master`.
5. Writes DSP parameters (`raphael_dsp.json`) with mathematically fitted pitch, pre-emphasis, and reverb taps.
6. Deploys the faster-whisper STT server with a homelab vocabulary prompt for domain-specific transcription accuracy.

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (hosts: `orin-nano`, become: true).

### Key Port Assignments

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

### Systemd & State Management

All eight services are managed as systemd units with `state: enabled`, ensuring they start on boot. The `profile_infra.yaml` tracks defined vs. detected state — currently showing **zero drift** between operator intent and machine reality. The `future` field is set to `high-speed-router`, indicating planned optimization work on the routing layer.

### Python Environment

The STT and TTS sidecars run in a dedicated venv at `/opt/raphael-multimodal/venv`, isolating them from system Python. The Whisper model uses `device="auto"` with `compute_type="int8"` for efficient GPU-accelerated inference on the Orin Nano's ARM architecture.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation. |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models. |
| **Q4_K_M** | A 4-bit quantization scheme balancing model size vs. quality for llama.cpp. |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with vector-searched context. |
| **SSH** | Secure Shell — encrypted remote terminal access protocol. |
| **STT** | Speech-to-Text — converting audio input into written text (Whisper model). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro-82M model). |
| **Venv** | Python virtual environment — an isolated directory for project-specific packages. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:04 AM EST.*
