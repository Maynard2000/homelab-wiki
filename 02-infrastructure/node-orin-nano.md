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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU memory budget yet capable of fast intent classification and request triage.

### STT & TTS Sidecars

The `migrate-tier0-to-orin-nano.yml` playbook deploys two Python-based sidecars under `/opt/raphael-multimodal/`:

- **STT (port 8001):** A FastAPI server running `faster-whisper` with the `small.en` model at `int8` precision. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **TTS (port 8880):** A Kokoro-82M ONNX-based text-to-speech server with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

Both run in an isolated Python venv at `/opt/raphael-multimodal/venv` with dependencies including `fastapi`, `uvicorn`, `onnxruntime`, and `soundfile`.

### RAG & Mapper

The RAG stack lives under `/opt/raphael-rag/` with dedicated subdirectories for `qdrant_storage` and `cache`. The Raphael Mapper (port 8003) is deployed via `deploy_mapper.yml` and handles AST-based repository mapping and web contract extraction.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | `orin-nano` | AST Repo & Web Mapper |

Both playbooks use `become: true` (root escalation) and target the `orin-nano` host group. The migration playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree owned by user `maynard`, sets up the Python venv, copies pre-staged Kokoro ONNX model files from `ai-master`, and writes the FastAPI server scripts.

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

Every service is managed as a systemd unit with `state: enabled`, ensuring automatic start on boot. The node reports **zero drift** — all defined services are detected as running, confirming configuration integrity.

### Directory Layout

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX + voices |
| `/opt/raphael-multimodal/venv/` | Python virtualenv |
| `/opt/raphael-rag/` | RAG API + Qdrant data |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database. |
| **SSH** | Secure Shell — encrypted remote terminal access protocol. |
| **STT** | Speech-to-Text — converting audio input into written text (Whisper model). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro model). |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Zero Drift** | A state where all defined/intended services match detected/running reality — no configuration gaps. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:48 AM EST.*
