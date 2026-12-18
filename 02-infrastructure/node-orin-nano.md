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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's GPU memory budget yet capable of fast intent classification and request triage.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward technical terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

The RAG stack pairs **Qdrant** (vector database on port 6333) with a dedicated **raphael-rag** API service (port 8002) and a **raphael-mapper** (port 8003) that builds and maintains the AST-based web contract map.

## Deployment & Wiring

### Directory Layout

All Tier-0 services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag`:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | Embedding cache |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs faster-whisper/kokoro-onnx/FastAPI, copies Kokoro ONNX models and voices, writes DSP parameters, and deploys the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`, etc.), ensuring automatic restart on failure and boot-time activation. The NFS server uses the standard `nfs-kernel-server.service`.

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

**Drift: none.** All eight defined services are detected as running. The node is fully aligned with its declared intent in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **NFS** | Network File System — protocol for sharing directories over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models |
| **RAG** | Retrieval-Augmented Generation — technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **STT** | Speech-to-Text — converting audio recordings into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency processing layer; handles routing and sensory I/O |
| **Tier-1** | Mid-weight inference layer (e.g., `maynard-Z170N-Gaming-5`) for tactical reasoning |
| **Tier-2** | Deep strategic reasoning layer (e.g., `agx-orin`) for large-model workloads |
| **Drift** | Discrepancy between defined intent and detected reality on a node |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:51 PM EST.*
