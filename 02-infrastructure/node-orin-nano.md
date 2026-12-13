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

The Raphael Router runs Qwen2.5-3B as a fast-triage LLM, classifying incoming requests before forwarding heavier workloads to tier-1 or tier-2 nodes.

### Software Stack (from deploy playbooks)

The Tier-0 multimodal stack is deployed under `/opt/raphael-multimodal` with an isolated Python venv. Key packages include:

- **faster-whisper** — STT engine running `small.en` model at int8 precision
- **kokoro-onnx** — TTS engine using Kokoro-82M ONNX model with custom DSP parameters
- **FastAPI + Uvicorn** — HTTP serving layer for all sidecars
- **onnxruntime** — ONNX model inference runtime

The RAG stack lives at `/opt/raphael-rag` with local Qdrant storage and cache directories.

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 sensory stack deploy |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP config
├── venv/         # Isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### Port Map Summary

| Port | Function |
|---|---|
| 2049 | NFS file sharing |
| 6333 | Qdrant vector DB API |
| 8001 | STT (Whisper) HTTP API |
| 8002 | RAG API |
| 8003 | AST/Web Mapper |
| 8080 | OtterWiki web interface |
| 8085 | Tier-0 Router (Qwen2.5-3B) |
| 8880 | TTS (Kokoro-82M) HTTP API |

### Drift Status

Defined: **active** · Detected: **active** · Drift: **none**

All eight services are confirmed running and match their defined intent. The future role `tier-0-fast-triage-router` is already partially realized via the Raphael Router service on port 8085.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference; the `.gguf` extension denotes this format. |
| **NFS** | Network File System — a protocol allowing one machine to share directories over the network for remote mounting. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before answering, reducing hallucination. |
| **STT** | Speech-to-Text — converting spoken audio into written text (also called ASR, Automatic Speech Recognition). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., RAG, STT). |
| **Uvicorn** | A lightning-fast ASGI web server for Python, commonly paired with FastAPI for serving ML model endpoints. |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Zero Drift** | State where all detected running services exactly match the operator-defined intent — no rogue or missing services. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:31 PM EST.*
