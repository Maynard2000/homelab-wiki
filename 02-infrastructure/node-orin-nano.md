# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is a lightweight NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation (RAG).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA GPU accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over SSH at its configured IP and FQDN.

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models (Qwen2.5-3B for routing, Whisper-small for STT, Kokoro-82M for TTS) so that heavier tier-1 and tier-2 nodes (maynard-Z170N-Gaming-5 and agx-orin) are reserved for deep strategic reasoning and large-model workloads.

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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's memory envelope yet capable of fast intent classification and request triage.

### Key Application Stack

- **STT (Speech-to-Text):** `faster-whisper` with the `small.en` model at int8 precision, served via FastAPI/Uvicorn. Includes a homelab-specific vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).
- **TTS (Text-to-Speech):** Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) for a tuned voice profile.
- **RAG:** Qdrant vector database with local storage at `/opt/raphael-rag/qdrant_storage`, backed by the `raphael-rag` API service.
- **Mapper:** AST-based repository and web contract mapper (`raphael-mapper`), deployed via dedicated Ansible playbooks.
- **NFS:** Kernel NFS server exporting local storage to other homelab nodes.

---

## Deployment & Wiring

### Directory Layout

All application code lives under `/opt/raphael-multimodal` with subdirectories for STT, TTS, and a shared Python venv. RAG data resides at `/opt/raphael-rag`.

```
/opt/raphael-multimodal/
├── venv/              # Shared Python virtualenv
├── stt/server.py      # faster-whisper FastAPI server
├── tts/
│   └── kokoro/        # Kokoro-82M ONNX model + voices
│       ├── kokoro-v1.0.onnx
│       ├── voices-v1.0.bin
│       └── raphael_dsp.json
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

### Ansible Playbooks

Deployment is fully automated via Ansible playbooks targeting `hosts: orin-nano` with `become: true`:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Installs STT, TTS, RAG, and system deps |
| `deploy_mapper.yml` | Deploys AST repo & web contract mapper |

The migration playbook installs system packages (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the venv, installs Python dependencies (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`), copies pre-staged model files, and writes service configurations.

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

The node reports **zero drift** — all defined services are detected running, and the future role (`tier-0-fast-triage-router`) is planned but not yet active. The loaded model on port 8085 confirms the router is operational with its quantized Qwen2.5-3B model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — protocol for sharing directories over the network. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before generating an LLM response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into synthesized audio output. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles triage and routing before escalating to heavier tiers. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. Zero drift means perfect alignment. |
| **Quantized (Q4_K_M)** | A model compression technique reducing precision to 4-bit with K-quant mixed precision, trading minimal accuracy for significant memory/speed gains. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:29 PM EST.*
