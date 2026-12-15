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

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Targets `hosts: orin-nano` with `become: true`.
2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper.

### Directory Layout (from `migrate-tier0-to-orin-nano.yml`)

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal` | Multimodal root |
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro TTS model & voices |
| `/opt/raphael-rag` | RAG root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant persistent data |
| `/opt/raphael-rag/cache` | RAG cache |

All directories are owned by user `maynard` with mode `0755`.

### System Dependencies

The playbook installs via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. A dedicated Python venv is created at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### STT Service Detail

The STT server (`raphael-stt`, port 8001) runs **faster-whisper** with model `small.en`, device `auto`, compute type `int8`. It exposes:

- `GET /health` — returns status, node name, and model identifier.
- `POST /v1/audio/transcriptions` — accepts audio file uploads and returns transcriptions.

A homelab vocabulary prompt is baked in to bias transcription toward domain terms (Raphael, SeaweedFS, Qdrant, Tailscale, Proxmox, etc.).

### TTS Service Detail

The TTS service (`raphael-tts`, port 8880) uses **Kokoro-82M** via `kokoro-onnx`. The model bundle (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) is pre-staged from `ai-master` and copied to the Kokoro directory. A custom DSP parameter file (`raphael_dsp.json`) applies fitted audio processing: pitch lift 1.08, pre-emphasis 0.085, three-tap reverb, stereo widening at 6.8 ms, and MSE loss of 0.201.

### Router Service

The `raphael-router` (port 8085) runs `Qwen2.5-3B-Instruct-Q4_K_M.gguf` as a fast triage model — the future `tier-0-fast-triage-router` role is already operational at the service level.

### Port Summary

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

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A binary model file format optimized for `llama.cpp` inference, supporting quantization. |
| **MSE** | Mean Squared Error — a metric quantifying the difference between predicted and actual signal; lower is better. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before generating a response, improving factual accuracy. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:53 PM EST.*
