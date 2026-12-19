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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb for a tuned voice profile.

Both sidecars share an isolated Python venv at `/opt/raphael-multimodal/venv` with dependencies including `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds the Python venv, installs pip packages, copies the Kokoro ONNX model and voices bundle from `ai-master`, and writes the DSP parameters and server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

All eight services run as systemd units with `state: enabled`, ensuring they start on boot. The drift status is **none** — every defined service is detected as running, confirming configuration integrity.

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | none |

The node is fully operational with no configuration gaps between intent and reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting audio input into written text (handled by Whisper here) |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (handled by Kokoro here) |
| **Uvicorn** | A lightweight ASGI web server for Python, commonly paired with FastAPI |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Zero drift** | A state where the defined (intended) configuration perfectly matches the detected (actual) running state |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:38 PM EST.*
