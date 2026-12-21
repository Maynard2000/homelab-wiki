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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on constrained hardware.

### Directory Layout

Deployment playbooks create the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` hosts the ML dependencies: `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`, `fastapi`, `uvicorn`, and `python-multipart`. System packages include `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, and `curl`.

### TTS DSP Parameters

The Kokoro-82M TTS sidecar uses a custom DSP configuration (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift of 1.08, pre-emphasis at 0.085, three-tap reverb (8.0/15.5/24.0 ms), and a stereo width of 6.8 ms. The fitted MSE loss is 0.20101.

### STT Configuration

The Whisper STT server runs `small.en` in `int8` compute type with `device="auto"` (GPU-accelerated when available). A homelab vocabulary prompt primes the model for domain-specific terms: *Raphael, Great Sage, SeaweedFS, Orin Nano, AGX Orin, z170n, ai-master, Tailscale, FastAPI, Uvicorn, Qdrant, Ansible, Proxmox, Docker, Jellyfin, Immich*.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack deploy |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (root privileges).

### Key Deployment Steps

The `migrate-tier0-to-orin-nano.yml` playbook executes in order:

1. **Install system dependencies** — apt packages for audio, Python, and networking.
2. **Create directory structure** — loop over all paths under `/opt/raphael-multimodal` and `/opt/raphael-rag`.
3. **Create Python venv** — idempotent via `creates:` guard on `venv/bin/pip`.
4. **Install pip packages** — all ML and API libraries into the venv.
5. **Copy Kokoro model bundle** — `kokoro-v1.0.onnx` and `voices-v1.0.bin` staged from `ai-master` via `/tmp/kokoro-stage/`.
6. **Write DSP config** — `raphael_dsp.json` with fitted parameters.
7. **Write STT server** — FastAPI app with Whisper model and homelab vocabulary.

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

The node reports **zero drift** — all defined services are detected as running, and all detected services match their defined intent. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations per the homelab state semantics.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text using models like Kokoro. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucinations. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them remotely. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape sound quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different frameworks and hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:21 PM EST.*
