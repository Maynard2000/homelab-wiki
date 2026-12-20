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

The Raphael Router runs Qwen2.5-3B-Instruct quantized to Q4_K_M — a small, fast model optimized for intent classification and fast triage rather than deep reasoning.

### Directory Layout

The Tier-0 deployment creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and `FastAPI`/`Uvicorn`, then stages the Kokoro-82M ONNX model and voice bundle.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### Key Deployment Details

- **Python venv**: Isolated at `/opt/raphael-multimodal/venv` to avoid system Python conflicts.
- **STT model**: `small.en` Whisper variant, running with `int8` compute type and `device="auto"` for GPU acceleration.
- **STT vocabulary prompt**: Pre-loaded with homelab-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.) to improve transcription accuracy.
- **TTS DSP parameters**: A fitted `raphael_dsp.json` configures pitch lift (1.08), pre-emphasis (0.085), and a three-tap delay profile for the Great Sage voice character.
- **Kokoro model files**: `kokoro-v1.0.onnx` and `voices-v1.0.bin` are pre-staged from `ai-master` and copied to the Kokoro directory.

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

The node reports **zero drift** — all defined services are detected as running, and no unplanned services are observed. The `future` status field indicates `high-speed-router`, aligning with the planned `tier-0-fast-triage-router` role.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, delay) to shape voice output. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `orin-nano.homelab.local`) used to reach the node on the network. |
| **GGUF** | A model file format optimized for `llama.cpp` inference, supporting quantization levels like Q4_K_M. |
| **NFS** | Network File System — a protocol allowing remote machines to access files over the network as if locally mounted. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Q4_K_M** | A quantization scheme (4-bit K-quant, Medium) that reduces model size and memory usage with minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — the process of converting audio (voice input) into written text using models like Whisper. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio using models like Kokoro. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:10 PM EST.*
