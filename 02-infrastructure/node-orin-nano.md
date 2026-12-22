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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. The TTS sidecar uses **Kokoro-82M** (ONNX format) with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. Both run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`.

The RAG stack uses **Qdrant** as the vector database with storage at `/opt/raphael-rag/qdrant_storage`. The Raphael RAG API and AST Repo/Web Contract Mapper are deployed alongside it.

## Deployment & Wiring

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model & voices |
| `/opt/raphael-rag/` | RAG API & Qdrant storage |
| `/opt/raphael-rag/cache/` | RAG cache directory |

### Ansible Playbooks

Two primary playbooks target this node:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, sets up the Python venv, installs faster-whisper/kokoro-onnx/FastAPI packages, copies the Kokoro-82M ONNX model and voices bundle, writes DSP parameters, and deploys the STT and TTS server scripts.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano.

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

### Drift Status

Defined: **active** · Detected: **active** · [Drift](/glossary#drift): **none**

All eight defined services are confirmed running. The future role `tier-0-fast-triage-router` is planned but not yet active; the `raphael-router` service on port 8085 with Qwen2.5-3B-Instruct is already operational as a stepping stone toward that goal.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting audio input into written text, handled here by Whisper. |
| **TTS** | Text-to-Speech — converting written text into spoken audio, handled here by Kokoro-82M. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other nodes can mount them. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.lab`) that uniquely identifies a host on the network. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **aarch64** | ARM 64-bit architecture — the CPU instruction set used by the Jetson Orin Nano (as opposed to x86_64 used by desktop CPUs). |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for AI inference acceleration. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) to shape output quality. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **systemd** | The init system and service manager on modern Linux — responsible for starting, stopping, and monitoring services. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **FastAPI / Uvicorn** | FastAPI is a modern Python web framework; Uvicorn is the ASGI server that runs it. Together they serve HTTP APIs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:37 AM EST.*
