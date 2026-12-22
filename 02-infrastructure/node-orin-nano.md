# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The deployment playbook provisions the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### STT Sidecar

The speech-to-text service uses **faster-whisper** with the `small.en` model at `int8` compute type on auto device selection. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Sidecar

The text-to-speech service uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. A custom DSP configuration (`raphael_dsp.json`) applies pitch lift (1.08), pre-emphasis (0.085), and a three-tap reverb profile tuned for the Great Sage voice character.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Provisions the full Tier-0 stack: system dependencies (ffmpeg, libsndfile1, python3-venv), directory structure, Python venv, faster-whisper + kokoro-onnx packages, model files, DSP config, and service scripts.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks target `hosts: orin-nano` with `become: true` for privileged operations.

### Python Dependencies

The isolated venv at `/opt/raphael-multimodal/venv` contains:

- `fastapi` + `uvicorn[standard]` — ASGI server
- `faster-whisper` — Optimized Whisper inference
- `kokoro-onnx` + `onnxruntime` — TTS engine
- `soundfile` + `numpy` — Audio I/O
- `python-multipart` — File upload handling

### System-Level Packages

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### Network Ports Summary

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

The node reports **zero drift** — all defined services are detected as running, and no future services are pending beyond the planned `tier-0-fast-triage-router` role designation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with retrieved context from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals |
| **ASGI** | Asynchronous Server Gateway Interface — Python standard for async web servers |
| **ONNX** | Open Neural Network Exchange — open format for ML models |
| **FQDN** | Fully Qualified Domain Name — complete domain address (e.g., `host.lan`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **aarch64** | 64-bit ARM architecture |
| **GPU** | Graphics Processing Unit — parallel compute hardware for AI workloads |
| **systemd** | Linux init system and service manager |
| **Docker** | Container platform for packaging applications |
| **Drift** | Discrepancy between defined intent and detected reality |
| **Tier-0** | The fastest, lightest compute tier handling routing and sensory I/O |
| **Venv** | Python virtual environment — isolated dependency space |
| **GGUF** | File format for quantized llama.cpp models |
| **INT8** | 8-bit integer quantization — reduces model size/speed tradeoff |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:21 AM EST.*
