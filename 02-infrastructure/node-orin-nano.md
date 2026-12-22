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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on edge hardware.

### Directory Layout

The [Tier-0](/glossary#tier-0) deployment creates the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

A dedicated Python virtualenv lives at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system audio/Python dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree, builds the venv, copies the Kokoro-82M ONNX model and voices bundle from ai-master, writes the DSP parameter file (`raphael_dsp.json`), and deploys the faster-whisper STT server with a homelab vocabulary prompt.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks run with `become: true` and target `hosts: orin-nano`.

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant HTTP | TCP |
| 8001 | STT (Whisper) | HTTP |
| 8002 | RAG API | HTTP |
| 8003 | Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Router (LLM) | HTTP |
| 8880 | TTS (Kokoro) | HTTP |

### Drift Status

Defined services match detected services exactly. Drift is reported as **none**. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations per the homelab state semantics.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, reducing hallucination. |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper does this here). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro-82M does this here). |
| **NFS** | Network File System — a protocol allowing one machine to mount directories from another over the network. |
| **DSP** | Digital Signal Processing — mathematical adjustments to audio (pitch, reverb, emphasis) applied by the TTS pipeline. |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained ML models that runs across multiple frameworks. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **aarch64** | The 64-bit ARM instruction set architecture used by Jetson devices. |
| **GPU** | Graphics Processing Unit — a parallel processor used to accelerate ML inference. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **Drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state). Zero drift = perfect alignment. |
| **Q4_K_M** | A 4-bit quantization scheme for GGUF models — reduces memory usage at slight quality cost, ideal for edge devices. |
| **GGUF** | A model file format optimized for llama.cpp inference, supporting metadata and quantization. |
| **systemd** | The init system and service manager on Linux — controls which services start at boot and monitors them. |
| **Ansible** | An automation tool that applies configuration to remote servers via YAML playbooks over SSH. |
| **venv** | Python virtual environment — an isolated directory with its own packages, preventing dependency conflicts. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:03 AM EST.*
