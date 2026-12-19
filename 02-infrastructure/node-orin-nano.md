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

### STT Pipeline

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab-specific vocabulary prompt to improve recognition of domain terms (Raphael, SeaweedFS, Tailscale, Qdrant, etc.).

### TTS Pipeline

Text-to-speech runs **Kokoro-82M** via ONNX Runtime with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap gain staging for a tuned voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

### Directory Structure

The `migrate-tier0-to-orin-nano.yml` playbook creates the following layout on NVMe storage:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### Key Deployment Steps

1. **System dependencies** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Python venv** — creates an isolated virtualenv at `/opt/raphael-multimodal/venv`.
3. **Package install** — pip-installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`.
5. **DSP config** — writes mathematically fitted DSP parameters (pitch lift 1.08, MSE loss 0.201).
6. **Service registration** — each sidecar is registered as a systemd unit and enabled.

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

The node reports **zero drift** — all eight defined services are detected and running. The future role `tier-0-fast-triage-router` is already partially realized via the `raphael-router` service on port 8085.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with retrieved context from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, gain, emphasis) |
| **ONNX** | Open Neural Network Exchange — open format for AI models enabling cross-platform inference |
| **MSE** | Mean Squared Error — a loss metric measuring average squared difference between predicted and actual values |
| **Drift** | Divergence between defined (intended) state and detected (actual) state in IaC |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **FQDN** | Fully Qualified Domain Name — complete domain address (e.g., `orin-nano.homelab.local`) |
| **NVMe** | Non-Volatile Memory Express — high-speed storage protocol for flash drives |
| **GGUF** | GPT-Generated Unified Format — file format for quantized LLM weights used by llama.cpp |
| **Q4_K_M** | 4-bit K-quant Medium — a quantization scheme reducing model size with minimal quality loss |
| **INT8** | 8-bit Integer — quantization reducing floating-point models to 8-bit integers for faster inference |
| **Triage Router** | A fast, lightweight model that classifies incoming requests and routes them to the appropriate tier |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:32 AM EST.*
