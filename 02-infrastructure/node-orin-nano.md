# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd [init](/glossary#init) with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service currently holds one model in [VRAM](/glossary#vram):

- **`:8085` → `Qwen2.5-3B-Instruct-Q4_K_M.gguf`** — the fast-triage LLM used for intent classification and request routing.

### STT & TTS Sidecars

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` quantization, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The [TTS](/glossary#tts) sidecar uses **Kokoro-82M** ([ONNX](/glossary#onnx) runtime) with custom [DSP](/glossary#dsp) parameters tuned for the "Great Sage" voice profile — including pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening.

### RAG & Mapper

- **Raphael RAG** (`:8002`) provides the retrieval-augmented generation API, backed by the local Qdrant instance.
- **Raphael Mapper** (`:8003`) serves the AST repo & web contract mapper, deployed via the `deploy_mapper.yml` Ansible playbook.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

The `migrate-tier0-to-orin-nano.yml` playbook performs these key steps:

1. **System dependencies** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal` (STT/TTS) and `/opt/raphael-rag` (Qdrant storage, cache) on NVMe, owned by user `maynard`.
3. **Python venv** — isolated virtualenv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, and audio libraries.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) from ai-master.
5. **DSP config** — writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters.
6. **Server scripts** — deploys [STT](/glossary#stt) and TTS [FastAPI](/06-learning/how-rag-works) server scripts with health endpoints.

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

Per `profile_infra.yaml`, the node reports **drift: none** — all defined services are detected as running, and no future services are pending. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference. |
| **GPU** | Graphics Processing Unit — a parallel processor used for accelerating ML inference workloads. |
| **NFS** | Network File System — a protocol allowing remote machines to mount shared directories over the network. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, runnable across frameworks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before generating a response, reducing hallucination. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting spoken audio into written text (also called ASR, Automatic Speech Recognition). |
| **TTS** | Text-to-Speech — synthesizing human-like spoken audio from written text. |
| **Uvicorn** | A lightweight, fast ASGI web server for Python, commonly paired with FastAPI. |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by Jetson devices, Apple Silicon, and ARM servers. |
| **Drift** | The difference between *defined* (desired) state and *detected* (actual) state in infrastructure-as-code. Zero drift means the node matches its spec exactly.

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:25 PM EST.*
