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

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. It:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`).
2. Creates the directory tree under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache).
3. Builds an isolated Python venv and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, and `uvicorn`.
4. Copies the pre-staged **Kokoro-82M** ONNX model and voices bundle from ai-master.
5. Writes a DSP parameter file (`raphael_dsp.json`) with mathematically fitted pitch-lift, pre-emphasis, and reverb tap settings.
6. Deploys the **faster-whisper STT server** using the `small.en` model at int8 precision, seeded with a homelab vocabulary prompt for domain-specific transcription accuracy.

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (port 8003).

### Key Ports & Endpoints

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

### Systemd Units

Every service runs as a dedicated systemd unit (`.service`), all set to `enabled` state. This ensures automatic restart on failure and boot-time activation. The STT server runs via Uvicorn inside the Python venv at `/opt/raphael-multimodal/venv`.

### Pipeline Position

orin-nano is the **entry point** of the Raphael request pipeline:

1. **Voice input** arrives → STT (port 8001) transcribes via Whisper-small.
2. **Triage** → Router (port 8085) classifies intent using Qwen2.5-3B.
3. **RAG lookup** → RAG service (port 8002) queries Qdrant (port 6333) for context.
4. **Response synthesis** → forwarded to tier-1 (`maynard`) or tier-2 (`agx-orin`) for deep reasoning.
5. **Voice output** → TTS (port 8880) synthesizes speech via Kokoro-82M.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents/vectors. |
| **SSH** | Secure Shell — encrypted remote terminal access protocol. |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper model). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro model). |
| **Uvicorn** | A fast ASGI server for running Python web applications (FastAPI). |
| **Venv** | Python virtual environment — an isolated directory for Python packages. |
| **Drift** | The difference between defined (intended) state and detected (actual) state. |
| **Tier-0** | The fastest, lowest-latency processing layer — fast triage and routing. |
| **Tier-1** | Mid-weight inference node for tactical reasoning. |
| **Tier-2** | Deep strategic reasoning node for complex, large-model workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:39 AM EST.*
