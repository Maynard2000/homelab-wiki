# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Key Software Stack

The STT sidecar uses `faster-whisper` with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses `kokoro-onnx` with the Kokoro-82M ONNX model and a custom DSP parameter set (`raphael_dsp.json`) containing tuned pitch, pre-emphasis, and reverb tap values for the Great Sage voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack:

- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
- Creates directory structure under `/opt/raphael-multimodal` (STT, TTS) and `/opt/raphael-rag` (Qdrant storage, cache)
- Builds an isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI
- Copies pre-staged Kokoro-82M [ONNX](/glossary#onnx) model and voices bundle from ai-master
- Writes [DSP](/glossary#dsp) parameters and [FastAPI](/06-learning/how-rag-works) server scripts for both [STT](/glossary#stt) and [TTS](/glossary#tts)

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (port 8003).

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

### Port Map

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

All services run as systemd units under the `maynard` user context, with `become: true` for privileged operations during deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination. |
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text using models like Kokoro. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can mount them. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `orin-nano.local`). |
| **aarch64** | The 64-bit ARM instruction set architecture, used by Jetson devices and Apple Silicon. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **systemd** | The init system and service manager on modern Linux; controls how daemons start, stop, and restart. |
| **Docker** | A platform for running applications in isolated containers, portable across architectures. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) to shape voice output. |
| **Qdrant** | An open-source vector database optimized for fast similarity search over embeddings. |
| **Drift** | The difference between defined (intended) state and detected (actual) state; zero drift means perfect alignment. |
| **Tier-0** | The fastest, lowest-latency layer of the Raphael pipeline — handles routing and sensory I/O before heavier tiers engage. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across remote machines over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:42 PM EST.*
