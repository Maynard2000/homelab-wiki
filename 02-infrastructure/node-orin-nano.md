# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Directory Layout

The deployment playbook (`migrate-tier0-to-orin-nano.yml`) establishes the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### STT Sidecar

The STT server (`/opt/raphael-multimodal/stt/server.py`) runs **faster-whisper** with the `small.en` model at `int8` precision on auto-detected device. It exposes:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A built-in homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Sidecar

The TTS service uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. Pre-staged model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are copied from the ai-master staging area. A custom DSP configuration (`raphael_dsp.json`) applies mathematically fitted parameters:

- Pitch lift: 1.08
- Pre-emphasis: 0.085
- Three-tap reverb (8.0ms, 15.5ms, 24.0ms)
- Stereo width: 6.8ms
- MSE loss target: 0.20101

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` contains: `fastapi`, `uvicorn`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`. System dependencies include `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, and `curl`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Full Tier-0 deployment: installs system packages, creates directory structure, builds the Python venv, stages Kokoro models, writes STT/TTS servers, and configures systemd units.
2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003).

Both playbooks use `hosts: orin-nano` with `become: true` for privilege escalation.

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

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`, `raphael-router.service`, `raphael-mapper.service`, `qdrant.service`, `otterwiki.service`, `nfs-kernel-server.service`). All are set to `enabled` state, ensuring boot-persistence.

### Drift Status

The node reports **zero drift** — all defined services are detected as running, and all detected services match their defined intent. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination. |
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing natural-sounding audio from written text. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other hosts can mount them remotely. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **aarch64** | 64-bit ARM architecture — the CPU instruction set used by Jetson devices (as opposed to x86_

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:47 PM EST.*
