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

The router service currently holds one model in memory:

- **Port 8085** → `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

This is the fast-triage model used for intent classification and request routing before forwarding heavier tasks to tier-1 or tier-2 nodes.

### STT Pipeline

The speech-to-text sidecar runs **faster-whisper** with the `small.en` model at `int8` precision on the GPU. It exposes a FastAPI endpoint at port 8001 and includes a homelab vocabulary prompt to improve transcription accuracy for technical terms (Raphael, SeaweedFS, Tailscale, Qdrant, etc.).

### TTS Pipeline

Text-to-speech uses **Kokoro-82M** via ONNX Runtime, served from port 8880. The model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged and deployed via Ansible. A custom DSP configuration (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap delay to shape the output voice character.

### RAG & Vector Storage

Qdrant listens on port 6333 with persistent storage under `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API on port 8002 handles embedding retrieval and context assembly. The Raphael Mapper on port 8003 provides AST repo and web contract mapping capabilities.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` on the NVMe drive:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | TTS model + DSP |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API + Qdrant data |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs packages (faster-whisper, kokoro-onnx, FastAPI, uvicorn), copies model files, and writes service code.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Systemd Units

Each service runs as an independent systemd unit, ensuring restart-on-failure and boot-time activation. The units are enabled and confirmed running with no drift between defined intent and detected state.

### Network Ports Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding its response in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text using a model like Whisper. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text using a model like Kokoro. |
| **NFS** | Network File System — a protocol allowing one machine to mount and read/write files on another over the network. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical operations applied to audio (pitch, reverb, equalization) to shape sound quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different frameworks and hardware. |
| **aarch64** | The 64-bit ARM processor architecture used by Jetson devices, Apple Silicon, and many servers. |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for AI inference and training. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.lan`) that uniquely identifies a host on a network. |
| **Drift** | The difference between what is configured (defined) and what is actually running (detected). Zero drift means perfect alignment. |
| **systemd** | The init system and service manager on modern Linux — handles starting, stopping, and monitoring daemons. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Uvicorn** | A fast ASGI web server for Python — commonly paired with FastAPI to serve HTTP APIs. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:00 AM EST.*
