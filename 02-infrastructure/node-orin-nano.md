# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on edge hardware.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` compute type, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The [TTS](/glossary#tts) sidecar runs **Kokoro-82M** via [ONNX](/glossary#onnx) Runtime with custom [DSP](/glossary#dsp) parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the Raphael voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, installs faster-whisper/kokoro-onnx/FastAPI dependencies, copies pre-staged Kokoro-82M ONNX model and voices, and writes the STT/TTS server scripts.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

All services run as systemd units owned by user `maynard`, enabled at boot, and confirmed running with no drift between defined intent and detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, via Kokoro-82M). |
| **NFS** | Network File System — a protocol allowing remote machines to access files over the network as if local. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `orin-nano.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by Jetson devices. |
| **GPU** | Graphics Processing Unit — a parallel processor used for accelerating AI inference. |
| **systemd** | The init system and service manager on Linux — handles starting/stopping daemons. |
| **Docker** | A containerization platform — packages apps with dependencies into portable containers. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis). |
| **Qdrant** | An open-source vector database optimized for similarity search in RAG pipelines. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles triage and sensory I/O. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **Ansible** | An automation tool that provisions and configures machines via YAML playbooks over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:21 AM EST.*
