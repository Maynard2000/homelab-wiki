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

---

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

The STT sidecar runs **faster-whisper** (`small.en`, int8 quantised) inside a dedicated Python venv at `/opt/raphael-multimodal/venv`. The TTS sidecar uses **kokoro-onnx** with the Kokoro-82M ONNX model and a custom DSP parameter set (`raphael_dsp.json`) tuned for the "Great Sage" voice character. Both are served via **FastAPI/Uvicorn**.

---

## Deployment & Wiring

### Directory Layout

All Tier-0 workloads live under two root trees on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS sidecars |
| `/opt/raphael-rag/` | RAG API + Qdrant storage |

Subdirectories include `stt/`, `tts/kokoro/`, `rag/qdrant_storage/`, and `rag/cache/`.

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure, builds the Python venv, installs pip packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`), copies the Kokoro ONNX model bundle from ai-master, writes DSP parameters, and deploys the STT server script with a homelab vocabulary prompt.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (`raphael-mapper`, port 8003) to orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

The node reports **zero drift** — all defined services are detected as running, and no future services are pending beyond the planned `tier-0-fast-triage-router` role promotion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, reverb). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **GGUF** | A quantised model file format used by llama.cpp for efficient local LLM inference. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector DB before answering. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **STT** | Speech-to-Text — converting audio input into written text (here, via Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output (here, via Kokoro). |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **Vector DB** | A database optimised for storing and searching high-dimensional embeddings (here, Qdrant). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:45 AM EST.*
