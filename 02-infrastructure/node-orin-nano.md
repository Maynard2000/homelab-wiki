# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` quantization, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar runs **Kokoro-82M** via `kokoro-onnx` with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The ONNX model and voices bundle are pre-staged and copied from `ai-master` during deployment.

The RAG stack uses **Qdrant** as the vector database with dedicated storage at `/opt/raphael-rag/qdrant_storage` and a cache directory at `/opt/raphael-rag/cache`.

## Deployment & Wiring

### Directory Structure

All multimodal services live under `/opt/raphael-multimodal` on the Orin Nano's NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |

### Ansible Playbooks

Two primary playbooks target orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, sets up the Python venv, installs faster-whisper/kokoro-onnx/FastAPI packages, copies the Kokoro model bundle, writes DSP parameters, and deploys the STT server with the homelab vocabulary prompt.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

Both playbooks run with `become: true` and target `hosts: orin-nano`.

### Port Map Summary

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

### Drift Status

Defined state: **active**. Detected state: **active**. Drift: **none**. All eight services are confirmed running and match their declared intent in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding its response in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can mount and read/write them. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.lan`) that uniquely identifies a host on the network. |
| **SSH** | Secure Shell — an encrypted protocol for remote command-line access to a machine. |
| **aarch64** | The 64-bit ARM processor architecture, used by Apple Silicon, Raspberry Pi 4/5, and NVIDIA Jetson devices. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, also used for AI inference. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine-learning models so they can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, equalization) to shape sound quality. |
| **Drift** | The difference between what is *declared* in configuration (intent) and what is *actually running* on the machine (reality). Zero drift means perfect alignment. |
| **systemd** | The init system and service manager on most modern Linux distributions; it starts, stops, and monitors long-running services. |
| **Ansible** | An automation tool that uses YAML "playbooks" to configure and deploy software across multiple machines over SSH. |
| **Vector DB** | A database optimized for storing and searching high-dimensional numerical embeddings — the core storage behind RAG systems. |
| **Qdrant** | A specific open-source vector database written in Rust, commonly used for RAG workloads. |
| **Tier-0** | The fastest, lowest-latency tier in the Raphael pipeline — handles quick routing decisions and sensory I

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:51 AM EST.*
