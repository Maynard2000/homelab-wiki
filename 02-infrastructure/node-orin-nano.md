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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's edge GPU yet capable of fast intent classification and request triage.

### Key Software Stack

- **STT**: `faster-whisper` running the `small.en` model at `int8` precision via ONNX Runtime, served through a FastAPI/Uvicorn sidecar. A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).
- **TTS**: `kokoro-onnx` with the Kokoro-82M ONNX model, plus custom DSP parameters (`raphael_dsp.json`) tuned for pitch lift, pre-emphasis, and stereo width.
- **RAG**: Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`, backed by the Raphael RAG API.
- **Mapper**: AST repo and web contract mapper deployed via `deploy_mapper.yml`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services live under `/opt/raphael-multimodal` on the Orin Nano's NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS + models |
| `/opt/raphael-rag` | RAG API + Qdrant storage |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds the Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies pre-staged Kokoro ONNX model and voice bundles, writes DSP parameters, and deploys the STT and TTS server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root-level system changes.

### Port Map Summary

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

### Drift Status

The node reports **zero drift** — every defined service is detected and running. The `future` state lists `high-speed-router` as a planned enhancement, indicating the router role will eventually be promoted from future to active once fully validated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can read/write them remotely. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **aarch64** | The 64-bit ARM processor architecture used by the Jetson Orin Nano (as opposed to x86_64 used by desktop CPUs). |
| **GPU** | Graphics Processing Unit — a parallel processor originally designed for graphics, now widely used for AI/ML inference. |
| **systemd** | The init system and service manager on modern Linux — controls which programs start at boot and keeps them running. |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained ML models that can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, reverb) to shape sound quality. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **Drift** | The difference between what you *intended* a system to look like (defined) and what it *actually* looks like (detected). Zero drift = perfect alignment. |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts between projects. |
| **Uvicorn** | A fast ASGI web server for Python — serves FastAPI applications in production. |
| **Tier

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:39 PM EST.*
