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

### Software Stack (from deploy playbooks)

The Tier-0 deployment installs the following into `/opt/raphael-multimodal`:

- **Python venv** with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, `numpy`
- **System packages**: `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`
- **Kokoro-82M ONNX model** (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) staged from ai-master
- **Custom DSP parameters** (`raphael_dsp.json`) with tuned pitch lift, pre-emphasis, and reverb taps for the Great Sage voice profile

Directory layout on NVMe:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M model + DSP config
├── venv/         # isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 sensory stack (STT, TTS, RAG) |
| `deploy_mapper.yml` | Raphael AST Repo & Web Contract Mapper |

Both playbooks target `hosts: orin-nano` with `become: true` (root privileges).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP (FastAPI) |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP (llama-server) |
| 8880 | Raphael TTS | HTTP (FastAPI) |

### Systemd Units

Every service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-tts.service`, etc.), ensuring automatic restart on failure and boot-time activation. The STT server exposes `/health` and `/v1/audio/transcriptions` endpoints via FastAPI/Uvicorn. The router runs a `llama-server` instance loaded with `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast triage decisions.

### Drift Status

The node reports **zero drift** — all defined services are detected and running. The `future` role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol allowing remote file access over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before answering |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper model) |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro model) |
| **Venv** | Python Virtual Environment — an isolated directory for Python packages, avoiding system-wide conflicts |
| **Zero Drift** | State where all defined/intended services match what is actually running — no gaps or extras |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:21 AM EST.*
