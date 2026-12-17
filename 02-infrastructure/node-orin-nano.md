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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.). The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

The `migrate-tier0-to-orin-nano.yml` playbook performs these key steps:

1. **System dependencies** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, and `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal` (STT/TTS) and `/opt/raphael-rag` (RAG + Qdrant storage) on NVMe, owned by user `maynard`.
3. **Python venv** — isolates `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, and `uvicorn` in `/opt/raphael-multimodal/venv`.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master` to `/opt/raphael-multimodal/tts/kokoro`.
5. **DSP config** — writes `raphael_dsp.json` with fitted reverb and pitch parameters.
6. **Service scripts** — deploys FastAPI server scripts for STT (port 8001) and TTS (port 8880).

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

### Drift Status

Current status: **defined = active, detected = active, drift = none**. All eight services are confirmed running and match the declared intent in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved context from a vector database |
| **NFS** | Network File System — protocol for sharing files over a network |
| **ONNX** | Open Neural Network Exchange — open format for AI models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — complete domain address (e.g., `orin-nano.home.lan`) |
| **NVMe** | Non-Volatile Memory Express — high-speed storage interface |
| **AST** | Abstract Syntax Tree — structured representation of source code used for mapping/analysis |
| **Drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — edge triage before deeper reasoning |
| **Q4_K_M** | A 4-bit quantization scheme for GGUF models — reduces memory/VRAM at slight quality cost |
| **INT8** | 8-bit integer precision — quantization method reducing model size for faster inference |
| **Venv** | Python virtual environment — isolated dependency space preventing package conflicts |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:29 AM EST.*
