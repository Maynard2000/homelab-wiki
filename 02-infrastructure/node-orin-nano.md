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

The Raphael Router runs Qwen2.5-3B as a fast triage model, classifying incoming requests before forwarding heavier tasks to tier-1 or tier-2 nodes.

---

## Deployment & Wiring

### Directory Layout

The Tier-0 deployment playbook (`migrate-tier0-to-orin-nano.yml`) provisions the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### System Dependencies

The playbook installs system packages via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. A dedicated Python virtual environment is created at `/opt/raphael-multimodal/venv` with pip packages: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### STT Sidecar (Port 8001)

The STT server uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Sidecar (Port 8880)

The TTS service uses **Kokoro-82M** (ONNX format) with pre-staged model weights (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) copied from `ai-master`. Custom DSP parameters are written to `raphael_dsp.json` with tuned pitch lift (1.08), pre-emphasis (0.085), and a three-tap reverb profile.

### RAG & Mapper (Ports 8002, 8003)

The RAG API (`raphael-rag.service`) and AST Repo & Web Contract Mapper (`raphael-mapper.service`) are deployed via dedicated Ansible playbooks (`migrate-tier0-to-orin-nano.yml` and `deploy_mapper.yml` respectively), both targeting `hosts: orin-nano` with `become: true`.

### NFS Export (Port 2049)

The node runs `nfs-kernel-server.service` to export storage volumes to other homelab nodes, enabling shared file access across the cluster.

### Drift Status

Current status: **defined = active, detected = active, drift = none**. All eight services are confirmed running and match their defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text using models like Kokoro |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving accuracy |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference |
| **INT8** | 8-bit integer quantization — compressing model weights to reduce memory and speed up inference at minimal quality loss |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure; zero drift means everything matches |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles routing, voice I/O, and quick classification |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.homelab.local`) |
| **AST** | Abstract Syntax Tree — a tree representation of code structure, used by the Mapper to understand repository contents |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface for SSDs, used here for fast model and data access |
| **Uvicorn** | A lightweight ASGI web server for Python, used to serve FastAPI applications |
| **ASGI** | Asynchronous Server Gateway Interface — the async Python web standard (successor to WSGI) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:25 AM EST.*
