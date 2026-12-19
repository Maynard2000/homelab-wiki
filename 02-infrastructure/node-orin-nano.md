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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.). The TTS sidecar uses **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. Both run inside an isolated Python venv at `/opt/raphael-multimodal/venv`.

## Deployment & Wiring

### Directory Layout

The Ansible playbooks create the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

### Ansible Playbooks

Two primary playbooks target orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory tree, sets up the Python venv, installs faster-whisper/kokoro-onnx/FastAPI packages, copies the Kokoro-82M ONNX model and voices bundle from ai-master, writes DSP parameters, and deploys the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano (port 8003).

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Network Exposure

| Port | Protocol | Function |
|---|---|---|
| 2049 | NFS | File sharing |
| 6333 | HTTP | Qdrant vector DB API |
| 8001 | HTTP | STT transcription API |
| 8002 | HTTP | RAG API |
| 8003 | HTTP | Mapper API |
| 8080 | HTTP | OtterWiki web UI |
| 8085 | HTTP | Router (llama-server) |
| 8880 | HTTP | TTS synthesis API |

All services are managed as systemd units, enabled at boot, and confirmed running with no configuration drift between defined intent and detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount and read/write them |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference without framework dependencies |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to improve output quality |
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for analysis and mapping |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `orin-nano.local`) |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state); zero drift means perfect alignment |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing decisions and sensory input before escalating to heavier compute nodes |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling semantic similarity search |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by the Jetson Orin Nano (as opposed to x86_64 on desktop/server CPUs) |
| **Venv** | Python virtual environment — an isolated directory containing a specific Python interpreter and packages, preventing dependency conflicts |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:07 AM EST.*
