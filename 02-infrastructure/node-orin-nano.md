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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU memory budget yet capable of fast intent classification and request triage.

### STT & TTS Sidecars

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward project-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** (ONNX format) with a custom DSP parameter set (`raphael_dsp.json`) featuring pitch lift, pre-emphasis, and multi-tap reverb tuned for the "Great Sage" voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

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

### Key Deployment Steps

1. **System dependencies** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Python venv** — creates isolated environment at `/opt/raphael-multimodal/venv`.
3. **Pip packages** — installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`.
5. **DSP config** — writes mathematically fitted Great Sage DSP parameters (pitch lift 1.08, MSE loss 0.201).
6. **Service registration** — each sidecar is registered as a systemd unit and enabled.

### Port Map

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

The node reports **zero drift** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **MSE** | Mean Squared Error — a measure of difference between predicted and actual values |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Uvicorn** | A fast ASGI (async) web server for Python, commonly paired with FastAPI |
| **Venv** | Python virtual environment — an isolated directory for project-specific packages |
| **Zero drift** | All defined/intended services match observed running state exactly |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:07 PM EST.*
