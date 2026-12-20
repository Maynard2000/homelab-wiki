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

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`.

The RAG stack uses **Qdrant** as the vector database with local storage under `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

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

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG sidecars |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

The migration playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`), and copies pre-staged Kokoro model files from `ai-master`.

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

**Drift: none.** All eight defined services are detected as running. The node is fully aligned with its declared intent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to spoken audio |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector DB before generating a response |
| **NFS** | Network File System — protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical audio shaping (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — portable format for running ML models across hardware |
| **AST** | Abstract Syntax Tree — structured representation of source code used for mapping/analysis |
| **FQDN** | Fully Qualified Domain Name — complete hostname like `orin-nano.home.local` |
| **Venv** | Python virtual environment — isolated package space preventing dependency conflicts |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-0** | The fastest, lowest-latency layer — handles quick routing and sensory I/O before escalating to heavier nodes |
| **Q4_K_M** | A 4-bit quantization format for GGUF models — balances size vs. quality |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:50 AM EST.*
