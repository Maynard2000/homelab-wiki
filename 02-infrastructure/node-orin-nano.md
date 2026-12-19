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

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward project-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack pairs **Qdrant** (vector database on port 6333) with the **Raphael RAG** API server (port 8002), backed by local NVMe storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG sidecars |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (root escalation).

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates this structure on NVMe:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages installed into the isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Port Map Summary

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

### Drift Status

Current state: **zero drift**. All eight defined services are detected as running. The node's status is `active` across defined, detected, and future dimensions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with relevant documents fetched from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **NVMe** | Non-Volatile Memory Express — high-speed storage interface for SSDs |
| **ONNX** | Open Neural Network Exchange — open format for representing ML models |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **FQDN** | Fully Qualified Domain Name — complete hostname (e.g., `orin-nano.home.lan`) |
| **Venv** | Python virtual environment — isolated package directory |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-0** | Fastest/lowest-latency tier in the routing hierarchy; handles quick triage |
| **GGUF** | File format for quantized LLM weights used by llama.cpp |
| **Q4_K_M** | 4-bit quantization scheme balancing size and quality for GGUF models |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:04 PM EST.*
