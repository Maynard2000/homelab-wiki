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

The router runs Qwen2.5-3B for fast tier-0 triage. STT uses `faster-whisper` with the `small.en` model at `int8` precision. TTS uses `kokoro-onnx` with the Kokoro-82M ONNX model and a custom DSP profile (`raphael_dsp.json`) tuned for the Great Sage voice character.

---

## Deployment & Wiring

### Directory Layout

All Tier-0 sidecars are deployed under `/opt/raphael-multimodal` on NVMe storage:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices + DSP
├── venv/         # Isolated Python virtualenv
```

RAG data lives at `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds the Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`, copies the Kokoro model bundle from `ai-master`, and writes the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper (`raphael-mapper.service` on port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-tts.service`, `raphael-rag.service`, `raphael-mapper.service`, `raphael-router.service`, `qdrant.service`, `otterwiki.service`, `nfs-kernel-server.service`). All are set to `enabled` state, ensuring they start on boot.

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

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) to shape output voice characteristics. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference of LLMs. |
| **NFS** | Network File System — a protocol allowing remote machines to mount and access files over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that augments LLM responses by fetching relevant context from a vector database before generation. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via faster-whisper). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (here, via Kokoro-82M). |
| **Uvicorn** | A lightweight ASGI (Async Server Gateway Interface) web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and querying high-dimensional embedding vectors, enabling semantic similarity search (here, Qdrant). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:10 AM EST.*
