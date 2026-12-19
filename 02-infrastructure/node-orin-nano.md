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

The router service on port 8085 serves **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast inference on the Orin Nano's GPU. This model acts as the fast-triage brain — classifying incoming requests and routing them to the appropriate tier-1 or tier-2 node.

### STT & TTS Sidecars

The speech-to-text sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, exposed via a FastAPI/Uvicorn server on port 8001. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The text-to-speech sidecar uses **Kokoro-82M** (ONNX format) on port 8880, with custom DSP parameters tuned for the "Great Sage" voice profile — including pitch lift, pre-emphasis, and multi-tap gain staging.

### Directory Layout

Key paths on the node's NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecars + venv |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system audio dependencies (ffmpeg, libsndfile1), creates the directory structure, sets up an isolated Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro-82M model bundle, writes DSP parameters, and deploys the STT and TTS FastAPI servers.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for privilege escalation.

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

The node reports **zero drift** — all eight defined services are detected as running, and the loaded model on port 8085 matches the expected Qwen2.5-3B-Instruct quantization. The future role `tier-0-fast-triage-router` is already functionally active via the router service, pending formal role promotion in the IaC profile.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, gain, emphasis). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantized model file format optimized for llama.cpp inference. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/Ansible rather than manual config. |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across frameworks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before answering. |
| **STT** | Speech-to-Text — converting audio input into written text (Whisper model). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (Kokoro model). |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:48 AM EST.*
