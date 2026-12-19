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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** (ONNX runtime) with a custom DSP profile (`raphael_dsp.json`) containing fitted pitch-lift, pre-emphasis, and multi-tap reverb parameters tuned for the homelab voice persona.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks provision orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (root escalation).

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates the following structure on NVMe:

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server script |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model + voices |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | Embedding cache |

### Key Deployment Steps

1. **System dependencies** — installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Python venv** — creates isolated environment at `/opt/raphael-multimodal/venv`.
3. **Python packages** — installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — copies pre-staged `kokoro-v1.0.onnx` and `voices-v1.0.bin` from ai-master.
5. **DSP config** — writes mathematically fitted `raphael_dsp.json` with pitch, reverb, and stereo parameters.
6. **Service scripts** — deploys FastAPI server scripts for STT (port 8001) and TTS (port 8880).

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

The node reports **zero drift** — all eight defined services are detected as running, and the loaded model on port 8085 matches the expected router configuration. The future role `tier-0-fast-triage-router` is planned but not yet reflected in service definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for program analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **INT8** | 8-bit integer quantization — reduces model size/compute at slight accuracy cost |
| **NFS** | Network File System — protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for deploying ML models cross-platform |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved context from a vector DB |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **STT** | Speech-to-Text — converting audio to written text (Whisper model) |
| **TTS** | Text-to-Speech — converting text to spoken audio (Kokoro model) |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency processing tier — handles routing/triage before deeper tiers |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:50 PM EST.*
