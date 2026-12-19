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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU yet capable of fast intent classification and request triage.

### STT & TTS Sidecars

The `migrate-tier0-to-orin-nano.yml` playbook deploys two voice sidecars under `/opt/raphael-multimodal/`:

- **STT (port 8001):** A FastAPI server running `faster-whisper` with the `small.en` model at `int8` precision. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).
- **TTS (port 8880):** A FastAPI server running `kokoro-onnx` with the Kokoro-82M ONNX model. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap gain staging tuned to minimize MSE loss (0.201).

Both sidecars share an isolated Python venv at `/opt/raphael-multimodal/venv` with dependencies including `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `soundfile`.

### RAG Stack

The RAG service (port 8002) and Qdrant vector database (port 6333) are co-located on orin-nano. Storage lives under `/opt/raphael-rag/` with dedicated subdirectories for `qdrant_storage` and `cache`. The Mapper service (port 8003) handles AST repo and web contract mapping, deployed via `deploy_mapper.yml`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | `orin-nano` | AST & web contract mapper |

Both playbooks target `hosts: orin-nano` with `become: true` (root escalation). Key variables:

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `rag_root` | `/opt/raphael-rag` |
| `stt_port` | `8001` |
| `tts_port` | `8880` |
| `qdrant_port` | `6333` |
| `rag_api_port` | `8002` |

### System Dependencies

The playbook installs system packages via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. Directory structure is created under NVMe storage owned by user `maynard`.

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

Current state: **zero drift**. All eight defined services are detected as running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations — though the router service is already operational on port 8085 with Qwen2.5-3B loaded.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, gain, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **INT8** | 8-bit integer quantization — reduces model size and speeds inference at minor accuracy cost. |
| **MSE** | Mean Squared Error — a loss metric measuring average squared difference between predicted and actual values. |
| **NFS** | Network File System — a protocol allowing remote filesystem access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses by fetching relevant context from a vector database before generation. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by Whisper). |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text (handled here

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:38 AM EST.*
