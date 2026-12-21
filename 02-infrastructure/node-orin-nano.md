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

The router runs a quantized Qwen2.5-3B instruct model for fast triage decisions — classifying incoming requests and routing them to the appropriate tier-1 or tier-2 compute node.

### STT Pipeline

The speech-to-text sidecar uses **faster-whisper** with the `small.en` model at `int8` precision. It runs as a FastAPI/Uvicorn server inside a dedicated Python virtualenv at `/opt/raphael-multimodal/venv`. A homelab vocabulary prompt primes the model for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.), reducing transcription errors on technical jargon.

### TTS Pipeline

Text-to-speech uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. The model and voice bundle (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged from the ai-master control node. A custom DSP profile (`raphael_dsp.json`) applies mathematically fitted parameters — pitch lift, pre-emphasis, multi-tap reverb, and stereo widening — to produce the signature "Great Sage" voice character.

### RAG & Vector Storage

Qdrant runs locally on port 6333 with persistent storage at `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API (port 8002) queries this vector store to provide context-augmented responses. A cache directory at `/opt/raphael-rag/cache` accelerates repeated lookups.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & DSP |
| `/opt/raphael-rag/` | RAG API & Qdrant storage |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, builds the Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro model bundle, writes the DSP config, and deploys the STT and TTS FastAPI servers.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003) to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for privileged operations.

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

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node reports **zero drift** between defined and detected state — every declared service is confirmed running.

### Network Access

The node is registered in the homelab inventory with a configured IP address, SSH port, and FQDN. NFS export on port 2049 allows other nodes to mount orin-nano storage, which is critical for sharing the Qdrant vector store and model artifacts across the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response, reducing hallucination and improving accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text using a speech recognition model. |
| **TTS** | Text-to-Speech — synthesizing natural-sounding audio from written text. |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories over the network as if they were local. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to alter sound characteristics. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **GGUF** | A binary model file format optimized for llama.cpp-based inference, supporting quantization levels (e.g., Q4_K_M). |
| **AST** | Abstract Syntax Tree — a tree representation of code structure, used by the Mapper to analyze repositories. |
| **Drift** | The difference between declared (defined) infrastructure state and observed (detected) reality. Zero drift means everything matches intent. |
| **Tier-0** | The

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:22 PM EST.*
