# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The deployment playbook (`migrate-tier0-to-orin-nano.yml`) establishes this structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` hosts the inference stack:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, int8 quantization)
- **kokoro-onnx** + **onnxruntime** — Kokoro-82M [TTS](/glossary#tts) engine
- **FastAPI** + **Uvicorn** — HTTP serving layer
- **soundfile**, **numpy** — audio processing utilities

System dependencies installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### TTS DSP Tuning

The Kokoro TTS sidecar uses a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap reverb (8.0/15.5/24.0 ms), and stereo width 6.8 ms. The model bundle (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) is pre-staged and copied from ai-master during deployment.

### STT Vocabulary Prompt

The Whisper [STT](/glossary#stt) server injects a homelab-specific vocabulary prompt to improve transcription accuracy for technical terms:

> *"Raphael, Great Sage, SeaweedFS, Orin Nano, AGX Orin, z170n, ai-master, Tailscale, FastAPI, Uvicorn, Qdrant, Ansible, Proxmox, Docker, Jellyfin, Immich."*

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Full Tier-0 deployment: installs system dependencies, creates directory structure, builds the Python venv, copies Kokoro models, writes STT/TTS server code, and configures systemd units.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003) to orin-nano with `become: true` for privileged operations.

### Port Map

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

### Systemd Integration

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.) with `state: enabled` ensuring boot-persistence. The discovery layer confirms all eight services are in `running` state with zero drift between defined intent and detected reality.

### Network Access

The node is registered in the homelab inventory with SSH access via its configured `ssh_port` and is addressable by FQDN on the local network. NFS export on port 2049 allows other nodes to mount orin-nano storage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in factual data. |
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text using models like Kokoro. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network for remote mounting. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `orin-nano.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The init system and service manager on modern Linux; handles starting, stopping, and monitoring daemons. |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by the Jetson Orin Nano (as opposed to x86_64 on desktop PCs). |
| **GPU

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:42 PM EST.*
