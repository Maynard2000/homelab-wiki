# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

The router model is a quantized 3B-parameter instruct model served via llama.cpp, providing fast intent classification and request triage without burdening upstream tier-1/tier-2 nodes.

### Key Software Stack

- **STT (Speech-to-Text):** `faster-whisper` running the `small.en` model at int8 precision, served via FastAPI/Uvicorn. Includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).
- **[TTS](/glossary#tts) (Text-to-Text):** Kokoro-82M [ONNX](/glossary#onnx) model with custom [DSP](/glossary#dsp) parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.
- **RAG:** Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`, backed by the Raphael RAG API.
- **Mapper:** AST repo and web contract mapper deployed via dedicated Ansible playbook (`deploy_mapper.yml`).

## Deployment & Wiring

### Directory Structure

All Tier-0 services are rooted under `/opt/raphael-multimodal` on NVMe storage:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP config
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### Ansible Playbooks

Deployment is automated via two primary playbooks:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, deps |
| `deploy_mapper.yml` | AST repo & web contract mapper |

The `migrate-tier0-to-orin-nano.yml` playbook performs these key steps:

1. **System dependencies:** Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Directory scaffolding:** Creates the multimodal and RAG directory trees owned by user `maynard`.
3. **Python venv:** Creates an isolated virtualenv at `/opt/raphael-multimodal/venv`.
4. **Package install:** Installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
5. **Model staging:** Copies pre-staged Kokoro-82M ONNX model and voices bundle from ai-master.
6. **DSP config:** Writes mathematically fitted reverb/EQ parameters (`raphael_dsp.json`).
7. **Service code:** Deploys [STT](/glossary#stt) and TTS FastAPI server scripts with health endpoints.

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

The node reports **zero drift** — all defined services are detected as running, and the loaded model on port 8085 matches the expected router configuration. The future role `tier-0-fast-triage-router` is planned but not yet active in the current state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, EQ). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference acceleration. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., Whisper). |
| **systemd** | The init system and service manager on modern Linux; manages unit files. |
| **TTS** | Text-to-Speech — converting written text into synthesized audio output. |
| **Uvicorn** | A fast ASGI server for Python, commonly paired with FastAPI for serving ML APIs. |
| **venv** | Python virtual environment — an isolated directory for Python packages

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:28 PM EST.*
