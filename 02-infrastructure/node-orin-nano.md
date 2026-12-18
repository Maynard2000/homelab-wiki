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
- **TTS (port 8880):** A Kokoro-82M ONNX-based text-to-speech server with custom DSP parameters (`raphael_dsp.json`) tuned for pitch lift, pre-emphasis, and stereo width.

Both run inside an isolated Python venv at `/opt/raphael-multimodal/venv` with dependencies including `fastapi`, `uvicorn`, `onnxruntime`, and `soundfile`.

### RAG & Vector Storage

Qdrant runs as a systemd-managed service on port 6333 with persistent storage under `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API (port 8002) and Raphael Mapper (port 8003) provide retrieval and AST/web-contract mapping capabilities respectively.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both use `become: true` for privilege escalation and target `hosts: orin-nano`.

### Key Directory Layout

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper server script |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model + voices |
| `/opt/raphael-rag/` | RAG API + Qdrant storage |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |

### System Dependencies

The migration playbook installs system packages via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. Python packages are installed into the isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### Network Exposure

All services bind to local ports on the Orin Nano's network interface. The node is reachable via SSH on its configured port. NFS export on port 2049 allows other homelab nodes to mount shared storage from orin-nano's NVMe.

### Drift Status

Current status: **zero drift**. All eight defined services are detected as running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, stereo) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname with domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local inference |
| **NFS** | Network File System — a protocol for sharing directories over a network |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **STT** | Speech-to-Text — converting audio recordings into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency processing layer; handles routing and triage before deeper analysis |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:07 AM EST.*
