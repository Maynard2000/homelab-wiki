# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on edge hardware.

### Directory Layout

The [Tier-0](/glossary#tier-0) deployment creates the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB persistence |
| `/opt/raphael-rag/cache` | Embedding cache |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full sensory stack: installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates a Python venv, installs `faster-whisper`, `kokoro-onnx`, and FastAPI/Uvicorn, copies the Kokoro-82M ONNX model and voices bundle, writes the STT server with a homelab vocabulary prompt, and configures the TTS sidecar with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb).

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks use `hosts: orin-nano` with `become: true` for privilege escalation.

### Key Ports & Services

| Port | Protocol | Function |
|---|---|---|
| 2049 | NFS | File sharing to cluster |
| 6333 | HTTP | Qdrant vector DB API |
| 8001 | HTTP | STT transcription API |
| 8002 | HTTP | RAG retrieval API |
| 8003 | HTTP | AST/web mapper API |
| 8080 | HTTP | OtterWiki web interface |
| 8085 | HTTP | Tier-0 router (LLM) |
| 8880 | HTTP | TTS synthesis API |

### STT Server Details

The Whisper STT server (`/opt/raphael-multimodal/stt/server.py`) runs `small.en` in `int8` compute type with `device="auto"` for GPU acceleration. It exposes:

- `GET /health` — status check returning node name and model
- `POST /v1/audio/transcriptions` — accepts audio file upload, returns transcription

A built-in homelab vocabulary prompt primes Whisper with domain-specific terms (Raphael, [SeaweedFS](/glossary#seaweedfs), Tailscale, Proxmox, etc.) to improve recognition accuracy.

### TTS DSP Configuration

The Kokoro-82M TTS sidecar uses a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift at 1.08, pre-emphasis at 0.085, a three-tap reverb (8.0/15.5/24.0 ms), and stereo width at 6.8 ms.

### Drift Status

Defined services match detected services exactly. **[Drift](/glossary#drift): none.** All eight services are enabled and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, grounding outputs in factual data. |
| **STT** | Speech-to-Text — converting audio input into written text, typically via models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text, handled here by Kokoro-82M. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other nodes can mount them. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used by the mapper for static analysis. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to shape output quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.homelab.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **aarch64** | 64-bit ARM architecture — the CPU instruction set used by the Jetson Orin Nano. |
| **GPU** | Graphics Processing Unit — a parallel processor used here for accelerating ML inference on edge hardware. |
| **Drift** | The difference between defined (intended) state and detected (actual) state; zero drift means perfect alignment. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **Uvicorn** | A fast ASGI server for Python, used to serve

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:01 AM EST.*
