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

The router runs a quantized 3B-parameter instruction-tuned model — small enough for the Orin Nano's GPU yet capable of fast intent classification and request triage.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack pairs **Qdrant** as the vector database with a dedicated `raphael-rag` API service, storing embeddings in `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Playbooks

Two primary Ansible playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG sidecars |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` for root privileges.

### Directory Layout

The migration playbook creates this structure on NVMe:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

All services are managed as systemd units with `state: enabled`, ensuring they survive reboots. The drift status is **none** — defined intent matches detected reality across all eight services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant documents from a vector store before generating |
| **NFS** | Network File System — a protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`) |
| **Drift** | The difference between declared configuration (intent) and observed reality on the machine |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage before escalating to heavier nodes |
| **Sensory Hub** | The node responsible for receiving raw inputs (voice, sensors) and converting them into machine-readable form |
| **Vector DB** | A database optimized for storing and searching high-dimensional embedding vectors (here, Qdrant) |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:32 PM EST.*
