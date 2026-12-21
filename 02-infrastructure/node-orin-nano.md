# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085, providing fast local triage and routing decisions without round-tripping to heavier tier-1 or tier-2 nodes.

### Directory Layout (from deploy playbooks)

The Tier-0 deployment playbook (`migrate-tier0-to-orin-nano.yml`) provisions the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system audio/Python dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree above, sets up an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`, copies the Kokoro-82M ONNX model and voices bundle, and writes the STT and TTS server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003) to orin-nano.

### Key Deployment Details

- **STT Server**: Runs `faster-whisper` with model `small.en` at `int8` compute type on auto device. Exposes `/health` and `/v1/audio/transcriptions` endpoints via FastAPI on port **8001**. Includes a homelab vocabulary prompt for domain-specific recognition.
- **[TTS](/glossary#tts) Server**: Kokoro-82M [ONNX](/glossary#onnx) model with custom [DSP](/glossary#dsp) parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb) served on port **8880**.
- **RAG [API](/glossary#api)**: Served on port **8002**, backed by local [Qdrant](/06-learning/how-rag-works) instance on port **6333**.
- **Router**: Qwen2.5-3B-Instruct on port **8085** for fast triage.

### systemd Units

Each service runs as a dedicated systemd unit (`.service`), ensuring automatic restart on failure and boot-time activation. All units are in `enabled` state with confirmed `running` detection — drift is **none**.

### Network Ports Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, grounding outputs in factual data. |
| **STT** | Speech-to-Text — converting audio input into written text. Here powered by faster-whisper. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. Here powered by Kokoro-82M. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can mount and access them. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used by the Mapper for static analysis. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to shape TTS output quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network (e.g., `orin-nano.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring daemons. |
| **Drift** | The difference between defined (intended) state and detected (actual) state. Zero drift means the node matches its spec exactly. |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles routing, voice I/O, and quick decisions before escalating to heavier compute. |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by the Jetson Orin Nano. |
| **GPU** | Graphics Processing Unit — a parallel processor used for accelerating

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:58 PM EST.*
