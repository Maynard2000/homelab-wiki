# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast inference on edge hardware.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`.

## Deployment & Wiring

### Directory Layout

All Tier-0 services deploy under `/opt/raphael-multimodal` (STT/TTS) and `/opt/raphael-rag` (RAG + Qdrant storage), owned by user `maynard`.

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory tree, builds an isolated Python venv, installs faster-whisper/kokoro-onnx/FastAPI packages, copies the Kokoro-82M ONNX model and voices bundle, and writes the DSP config and STT server code.
- **`deploy_mapper.yml`** — deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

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

Defined state matches detected state exactly — **drift: none**. All eight services are confirmed running. The future role `tier-0-fast-triage-router` is planned but not yet active in the detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding its response in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text (Whisper does this). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro does this). |
| **NFS** | Network File System — a protocol allowing one machine to mount directories from another over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **aarch64** | 64-bit ARM processor architecture — used by Jetson devices, Raspberry Pi, and Apple Silicon. |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for AI inference. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages startup, restarts, and logging of daemons. |
| **Docker** | A platform for running applications in isolated containers. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **Qdrant** | An open-source vector database optimized for fast similarity search over embeddings. |
| **Drift** | The difference between declared (defined) configuration and what's actually running (detected); zero drift means perfect alignment. |
| **Ansible** | An automation tool that configures machines by running declarative YAML "playbooks" over SSH. |
| **FastAPI / Uvicorn** | A modern Python web framework (FastAPI) and its ASGI server (Uvicorn) used to serve ML models as HTTP APIs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:33 PM EST.*
