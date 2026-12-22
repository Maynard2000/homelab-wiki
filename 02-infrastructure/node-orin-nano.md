# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models — Qwen2.5-3B-Instruct for routing, Whisper-small for STT, Kokoro-82M for TTS — so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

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

The router model (Qwen2.5-3B-Instruct) is a quantized 3-billion-parameter instruct model served via llama.cpp on port 8085, handling fast triage and routing decisions before requests are forwarded to tier-1 or tier-2 nodes.

### STT Sidecar

The `raphael-stt` service runs a **faster-whisper** server using the `small.en` model with `int8` quantization and `device="auto"` for GPU acceleration. It exposes:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A homelab vocabulary prompt primes Whisper with domain-specific terms (Raphael, [SeaweedFS](/glossary#seaweedfs), Tailscale, Proxmox, etc.) to improve recognition accuracy.

### TTS Sidecar

The `raphael-tts` service runs **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. It uses a custom DSP profile (`raphael_dsp.json`) with fitted parameters:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

The model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged and copied from the control node during deployment.

### Directory Layout

All multimodal services live under `/opt/raphael-multimodal/` with this structure:

```
/opt/raphael-multimodal/
├── stt/          # Whisper STT server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
```

RAG data lives under `/opt/raphael-rag/` with subdirectories for `qdrant_storage` and `cache`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`), and writes service code and DSP configs.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

### Systemd & State Management

All eight services are managed as systemd units with `state: enabled`, ensuring they start on boot. The `profile_infra.yaml` tracks defined vs. detected state — currently showing **zero drift**, meaning declared intent matches observed reality perfectly.

### Python Dependencies

The isolated venv at `/opt/raphael-multimodal/venv` contains:

- `fastapi` + `uvicorn[standard]` — ASGI web framework
- `faster-whisper` — Optimized Whisper inference
- `kokoro-onnx` + `onnxruntime` — TTS engine
- `python-multipart` — File upload handling
- `soundfile` + `numpy` — Audio processing

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — grounding LLM responses in external knowledge |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **NFS** | Network File System — protocol for sharing files over a network |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **GPU** | Graphics Processing Unit — parallel compute accelerator |
| **aarch64** | 64-bit ARM architecture (ARMv8-A) |
| **systemd** | Linux init system and service manager |
| **Docker** | Container platform for packaging applications |
| **ASGI** | Asynchronous Server Gateway Interface — Python async web standard |
| **ONNX** | Open Neural Network Exchange — portable model format |
| **MSE**

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:14 PM EST.*
