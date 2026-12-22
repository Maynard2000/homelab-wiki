# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models — Qwen2.5-3B-Instruct for routing, Whisper-small for STT, Kokoro-82M for TTS — so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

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

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The ONNX model and voice bundle are pre-staged and copied from the control node.

The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage` and a cache directory at `/opt/raphael-rag/cache`.

## Deployment & Wiring

### Directory Layout

All application code lives under `/opt/raphael-multimodal` with subdirectories for STT, TTS, and Kokoro models. The RAG stack uses `/opt/raphael-rag`. A dedicated Python virtual environment at `/opt/raphael-multimodal/venv` isolates all dependencies.

### System Dependencies

Installed via Ansible: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages include `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### Ansible Playbooks

Two primary playbooks target orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Creates directory structure, venv, installs dependencies, copies Kokoro models, writes DSP config, and deploys the STT server script.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks target `hosts: orin-nano` with `become: true` for privileged operations.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant HTTP API | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

### Drift Status

Defined state: **active**. Detected state: **active**. [Drift](/glossary#drift): **none**. All eight services are confirmed running and match their declared intent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text using models like Kokoro. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can mount them remotely. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.lan`) that uniquely identifies a host. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by Jetson devices and many modern ARM servers. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **systemd** | The init system and service manager on modern Linux; controls which services start at boot and monitors their health. |
| **Docker** | A containerization platform that packages applications with their dependencies into portable, isolated containers. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine over a network. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to shape output quality. |
| **Drift** | The difference between declared intent (defined state) and observed reality (detected state); zero drift means the system matches its configuration perfectly. |
| **Tier-0** | The fastest, lowest-latency layer of the inference pipeline — handles quick routing and sensory tasks before escalating to heavier compute. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across remote machines over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:05 PM EST.*
