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

The Raphael Router runs Qwen2.5-3B-Instruct quantized to Q4_K_M, providing fast local triage and intent classification without round-tripping to tier-1 or tier-2 nodes.

### Software Stack

The STT and TTS sidecars run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`, installed via Ansible. Key packages include:

- **faster-whisper** — optimized Whisper inference for STT
- **kokoro-onnx** — Kokoro-82M TTS engine via ONNX Runtime
- **FastAPI + Uvicorn** — async HTTP serving layer

The STT server uses the `small.en` Whisper model with `int8` compute type and includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses a pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) with a custom DSP parameter set (`raphael_dsp.json`) containing tuned pitch, pre-emphasis, and reverb tap values for voice character shaping.

---

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # ONNX model + voices + DSP config
└── venv/         # isolated Python environment

/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

### Ansible Playbooks

Two primary playbooks manage orin-nano deployment:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root-level operations. The migration playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds the Python venv, installs pip packages, copies the Kokoro model bundle from `ai-master`, and writes service code.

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

### Systemd Integration

Each service is managed as a systemd unit with `state: enabled`, ensuring automatic startup on boot. The drift status is **none** — all defined services are detected as running, confirming configuration integrity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Q4_K_M** | A 4-bit quantization scheme for GGUF models, balancing size reduction against quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro-82M). |
| **Uvicorn** | A lightweight ASGI HTTP server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Zero Drift** | A state where all defined/intended services match detected/running services exactly — no configuration gaps. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:48 AM EST.*
