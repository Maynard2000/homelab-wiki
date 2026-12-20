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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a hardcoded homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json` for the "Great Sage" voice character.

The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG). Installs system dependencies (`ffmpeg`, `libsndfile1`), creates the Python venv, installs `faster-whisper`, `kokoro-onnx`, and `onnxruntime`, copies pre-staged Kokoro ONNX models, and writes server scripts.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Drift Status

**Drift: none.** All eight defined services are detected running. The node is fully aligned with its declared intent in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio recordings into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant documents from a vector database before generating an answer |
| **RAG host** | The machine that stores the vector database and serves retrieval queries to other pipeline nodes |
| **Sensory hub** | The node responsible for capturing raw input (voice, sensors) and converting it into machine-readable form |
| **Tier-0** | The fastest, lightest processing layer — handles quick routing and sensory tasks before deeper analysis |
| **Tier-1** | Mid-weight inference node — handles tactical reasoning with medium-sized models |
| **Tier-2** | Deep strategic node — runs the largest models for complex multi-step reasoning |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different hardware accelerators |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape voice output |
| **NFS** | Network File System — a protocol allowing one machine to access files stored on another over the network |
| **Qdrant** | A specialized vector database optimized for storing and searching high-dimensional embeddings used in RAG |
| **GGUF** | A file format for quantized (compressed) LLM weights designed for efficient local inference with llama.cpp |
| **Drift** | The difference between what is declared (intent) and what is actually running (reality); zero drift means perfect alignment |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.homelab.local`) |
| **aarch64** | The 64-bit ARM processor architecture used by Jetson devices, Apple Silicon, and many embedded systems |
| **Ansible playbook** | A YAML file defining automated deployment tasks — the "recipe" for configuring a machine |
| **systemd** | The init system and service manager on modern Linux — controls which services start at boot and monitors them |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:28 AM EST.*
