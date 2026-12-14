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

The router runs a quantized 3B-parameter instruction-tuned model — small enough for the Jetson's memory envelope yet capable of fast intent classification and request triage.

### STT Pipeline

The speech-to-text sidecar uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab-specific vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

### TTS Pipeline

Text-to-speech runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters tuned for the "Great Sage" voice character:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

The model and voice bundle (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged and copied from the ai-master during deployment.

### Directory Layout

All Tier-0 services live under `/opt/raphael-multimodal` with the RAG stack at `/opt/raphael-rag`:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices
├── venv/         # Isolated Python venv
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`), creates the directory structure, builds an isolated Python venv, installs packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`), and writes service code and DSP configs.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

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

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node reports **zero drift** between defined intent and detected reality — every declared service is confirmed running.

### Python Dependencies

The isolated venv at `/opt/raphael-multimodal/venv` contains: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`. System-level packages include `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, stereo) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `orin-nano.local`) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient LLM inference |
| **INT8** | 8-bit integer quantization — reduces model size/speed at minor accuracy cost |
| **MSE** | Mean Squared Error — a measure of how well a model's output matches the target |
| **NFS** | Network File System — protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across runtimes |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **Venv** | Python Virtual Environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lightest inference layer — handles triage and sensory I/O |
| **Zero drift

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:09 PM EST.*
