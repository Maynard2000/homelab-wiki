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

### Status Summary

- **Defined:** active
- **Detected:** active
- **Drift:** none
- **Future status:** high-speed-router

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Targets `hosts: orin-nano` with `become: true`.
2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

### Directory Structure

The `migrate-tier0-to-orin-nano.yml` playbook creates the following layout on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant data |
| `/opt/raphael-rag/cache/` | RAG cache |

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### Python Environment

An isolated venv at `/opt/raphael-multimodal/venv` hosts: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### STT Server Details

The Whisper STT sidecar (`server.py`) runs `small.en` model with `device="auto"` and `compute_type="int8"`. It exposes:

- `GET /health` — health check
- `POST /v1/audio/transcriptions` — audio transcription endpoint

A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Configuration

Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) are pre-staged from ai-master. DSP parameters are written to `raphael_dsp.json` with fitted values:

| Parameter | Value |
|---|---|
| `pitch_lift` | 1.08 |
| `pre_emphasis` | 0.085 |
| `mse_loss` | 0.20101 |

### Port Map (Quick Reference)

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

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, reverb). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.lan`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, improving factual accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency tier in the Raphael pipeline — handles quick routing and sensory tasks before escalating to heavier tiers. |
| **Tier-1** | Mid-tier inference node (`maynard-Z170N-Gaming-5`) for fast tactical reasoning with medium-sized models. |
| **Tier-2** | Deep-strategist tier (`agx-orin`) for large-model, high-complexity workloads. |
| **Uvicorn** | A lightning-fast ASGI (Asynchronous Server Gateway Interface) web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts.

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:30 PM EST.*
