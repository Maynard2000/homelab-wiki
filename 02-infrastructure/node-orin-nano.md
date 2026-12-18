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

- **Defined:** active
- **Detected:** active
- **Future:** high-speed-router
- **Drift:** none

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the Tier-0 sensory, voice, and RAG sidecars. Key variables:

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `rag_root` | `/opt/raphael-rag` |
| `stt_port` | 8001 |
| `tts_port` | 8880 |
| `qdrant_port` | 6333 |
| `rag_api_port` | 8002 |

The playbook installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI/Uvicorn. It copies the pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`, writes DSP parameters (`raphael_dsp.json`), and deploys the STT server with a homelab-specific vocabulary prompt for accurate transcription of technical terms.

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (service on port 8003).

### Directory Structure

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper STT server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX model + voices + DSP
├── venv/         # Isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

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

### Systemd Units

All eight services run as systemd units with `state: enabled`, ensuring they start on boot and are managed via `systemctl`. The node uses `become: true` in Ansible for privilege escalation during deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, emphasis, reverb) applied to TTS output |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents from a vector database |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled by faster-whisper) |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled by Kokoro-82M) |
| **Uvicorn** | A fast ASGI server for Python, commonly used to serve FastAPI applications |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier tiers |
| **Drift** | The difference between defined (intended) state and detected (actual) state; zero drift means perfect alignment |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:54 AM EST.*
