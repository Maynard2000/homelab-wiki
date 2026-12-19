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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a hard-coded homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The model and voice bundle are pre-staged and copied from `ai-master` during deployment.

The RAG stack anchors on **Qdrant** for vector storage with a dedicated Raphael RAG API service handling retrieval logic.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are rooted under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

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
| `deploy_mapper.yml` | Deploys Raphael AST Repo & Web Contract Mapper |

The migration playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds an isolated Python venv, installs ML packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`), and copies pre-staged model artifacts.

### System Dependencies

Packages installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages installed in the venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Network Exposure

| Port | Protocol | Function |
|---|---|---|
| 2049 | NFS | File sharing |
| 6333 | HTTP | Qdrant vector DB API |
| 8001 | HTTP | STT transcription API |
| 8002 | HTTP | RAG retrieval API |
| 8003 | HTTP | AST/Web mapper API |
| 8080 | HTTP | OtterWiki web UI |
| 8085 | HTTP | Fast-triage LLM router |
| 8880 | HTTP | TTS synthesis API |

### Drift Status

**Drift: none.** All eight defined services are detected running. The node is fully aligned between declared intent and observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **RAG** | Retrieval-Augmented Generation — grounding LLM responses in a local vector database of known facts |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across runtimes |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **AST** | Abstract Syntax Tree — structured representation of source code used for analysis |
| **FQDN** | Fully Qualified Domain Name — complete hostname including domain suffix |
| **Drift** | Discrepancy between declared configuration (defined) and actual running state (detected) |
| **Tier-0** | The fastest, lowest-latency processing tier — handles routing and sensory I/O before heavier inference |
| **Venv** | Python virtual environment — isolated package directory preventing dependency conflicts |
| **Q4_K_M** | A 4-bit quantization scheme for GGUF models balancing size and quality |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:53 PM EST.*
