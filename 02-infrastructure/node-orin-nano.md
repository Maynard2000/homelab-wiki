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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's onboard GPU yet capable of fast intent classification and request triage.

### STT Pipeline

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab-specific vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

### TTS Pipeline

Text-to-speech runs **Kokoro-82M** via ONNX Runtime on port 8880. The deployment includes a custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted pitch-lift, pre-emphasis, and multi-tap reverb settings tuned for the "Great Sage" voice character.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 sensory stack (STT, TTS, RAG, Qdrant) |
| `deploy_mapper.yml` | Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root-level operations.

### Directory Structure

The `migrate-tier0-to-orin-nano.yml` playbook creates the following layout on NVMe:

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

### Key Dependencies

System packages installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant HTTP API | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG API | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router (LLM) | HTTP |
| 8880 | Raphael TTS | HTTP |

### Drift Status

Per `profile_infra.yaml`, orin-nano reports **drift: none** — all defined services are detected and running as expected. The node's status is `active` in both defined and detected states.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generating |
| **NFS** | Network File System — a protocol allowing remote file access over a network |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface protocol for SSDs |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier compute |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **INT8** | 8-bit integer quantization — reducing model precision to save memory and speed up inference with minimal quality loss |
| **GGUF** | A model file format optimized for llama.cpp inference, supporting quantized weights |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic analysis |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:55 PM EST.*
