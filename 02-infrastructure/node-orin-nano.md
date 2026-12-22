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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, the lightweight model used for fast intent classification and request triage before forwarding to heavier tier-1 or tier-2 nodes.

### Directory Layout

The Tier-0 multimodal stack is deployed under `/opt/raphael-multimodal` with the following structure:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro-82M TTS model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python virtualenv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Qdrant vector data |
| `/opt/raphael-rag/cache` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### STT Sidecar

The speech-to-text service uses **faster-whisper** with the `small.en` model at `int8` precision on auto-detected device. It exposes a FastAPI endpoint at `/v1/audio/transcriptions` and includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Sidecar

The text-to-speech service uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. A custom DSP profile (`raphael_dsp.json`) applies mathematically fitted parameters including pitch lift (1.08), pre-emphasis (0.085), and a three-tap reverb chain to produce the signature Great Sage voice.

## Deployment & Wiring

### Ansible Playbooks

Deployment is automated via two primary playbooks:

- **`migrate-tier0-to-orin-nano.yml`** — installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, sets up the Python venv, installs pip packages (faster-whisper, kokoro-onnx, FastAPI, uvicorn), copies the Kokoro model bundle, and writes the STT/TTS server scripts.
- **`deploy_mapper.yml`** — deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), ensuring automatic restart on failure and boot-time activation. The status block confirms `drift: none` — all defined services match detected reality.

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| 8 services | 8 services | None |

The node is fully converged. No manual intervention is required.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them remotely. |
| **aarch64** | The 64-bit ARM processor architecture, used in Jetson boards, phones, and Apple Silicon. |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for AI inference. |
| **systemd** | The init system and service manager on most modern Linux distributions; handles starting, stopping, and monitoring services. |
| **Docker** | A platform for running applications in isolated containers, packaging software with its dependencies. |
| **SSH** | Secure Shell — an encrypted protocol for remotely logging into and controlling a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models so they can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, equalization) to shape sound quality. |
| **Qdrant** | A vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **Drift** | The difference between what is configured (defined) and what is actually running (detected); zero drift means perfect convergence. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:19 PM EST.*
