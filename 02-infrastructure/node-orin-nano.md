# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` compute type, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The [TTS](/glossary#tts) sidecar uses **Kokoro-82M** ([ONNX](/glossary#onnx) format) with custom DSP parameters — pitch lift, pre-emphasis, multi-tap reverb, and stereo widening — tuned to produce a distinctive "Great Sage" voice character.

The RAG stack pairs **[Qdrant](/glossary#qdrant)** (vector database on port 6333) with the **raphael-rag** API service (port 8002) for embedding storage and semantic retrieval.

## Deployment & Wiring

### Ansible Playbooks

Deployment is fully automated via [Ansible](/glossary#ansible). Two key playbooks target orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — the primary provisioning playbook that:

1. Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
2. Creates the directory structure under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache)
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv`
4. Installs pip packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`
5. Copies pre-staged Kokoro-82M ONNX model and voices bundle from ai-master
6. Writes DSP configuration (`raphael_dsp.json`) and STT/TTS server scripts
7. Deploys systemd units for each service

**`deploy_mapper.yml`** — deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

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

The node reports **zero drift** — all defined services are detected as running, and all detected services match the defined intent. The `future` status field indicates the planned `high-speed-router` role, which is already partially realized through the raphael-router service running Qwen2.5-3B-Instruct.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination |
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them remotely |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.lan`) that uniquely identifies a host |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration |
| **systemd** | The init system and service manager on modern Linux — responsible for starting, stopping, and monitoring background services |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to alter sound characteristics |
| **AST** | Abstract Syntax Tree — a tree representation of code structure, used by the mapper to understand repository contents |
| **Drift** | The difference between declared intent (what should be running) and observed reality (what is actually running); zero drift means perfect alignment |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing/triage decisions before escalating to heavier compute |
| **aarch64** | The 64-bit ARM architecture — the CPU instruction set used by the Jetson Orin Nano (as opposed to x86_64 on desktop CPUs) |
| **Q4_K_M** | A 4-bit quantization scheme for GGUF models — compresses model weights to reduce memory usage while preserving reasonable quality |
| **Ansible** | An automation tool that provisions and configures machines using declarative YAML playbooks |
| **Vector DB** | A database optimized for storing and searching high-dimensional embedding vectors — the backbone of semantic search in RAG systems |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:51 PM EST.*
