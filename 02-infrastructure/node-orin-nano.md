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
| 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf |

### Key Application Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** in ONNX format with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the Raphael voice profile. Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged and deployed via Ansible.

The RAG service provides vector search against [Qdrant](/06-learning/how-rag-works), while the Mapper service handles AST-based repository and web contract mapping. The Router service runs the Qwen2.5-3B-Instruct model for fast intent classification and request triage.

## Deployment & Wiring

### Directory Structure

All Tier-0 services are rooted under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | TTS model & DSP |
| `/opt/raphael-multimodal/venv` | Python virtualenv |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |
| `/opt/raphael-rag/cache` | RAG cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory tree, builds the Python venv, installs pip packages (faster-whisper, kokoro-onnx, FastAPI, uvicorn), copies Kokoro model files, and writes the DSP config and STT server code.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service.

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Installed via pip (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Port Summary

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

All services are managed as systemd units, enabled at boot, and confirmed running with no drift between defined intent and detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text using models like Whisper. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount and access them remotely. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for program analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical operations applied to audio (pitch, reverb, emphasis) to shape sound quality. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **GGUF** | A binary model file format used by llama.cpp for efficient quantized LLM inference. |
| **Q4_K_M** | A quantization level (4-bit K-quant Medium) that reduces model size and memory usage with minimal quality loss. |
| **aarch64** | The 64-bit ARM processor architecture used by Jetson devices and many modern embedded systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific machine (e.g., `orin-nano.homelab.local`). |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring services. |
| **Drift** | The difference between what is configured (defined intent) and what is actually running (detected reality). Zero drift means perfect alignment. |
| **Tier-0** | The fastest, lowest-latency layer of the Raphael pipeline — handles quick triage, voice I/O, and routing before escalating to heavier compute tiers. |
| **Vector DB** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:25 PM EST.*
