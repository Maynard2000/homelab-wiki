# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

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

| Port | Model |
|---|---|
| 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf |

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` quantization, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) written to `raphael_dsp.json`.

All Python services run inside an isolated virtualenv at `/opt/raphael-multimodal/venv`.

## Deployment & Wiring

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

### Ansible Playbooks

Two primary playbooks target orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs faster-whisper and kokoro-onnx packages, copies the Kokoro-82M ONNX model and voices bundle from ai-master, and writes the DSP parameters and STT server code.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks run with `become: true` (root privileges) and target `hosts: orin-nano`.

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, reducing hallucination. |
| **STT** | Speech-to-Text — converting audio input into written text (here, using Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (here, using Kokoro-82M). |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them remotely. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `orin-nano.home.local`) that uniquely identifies a host on a network. |
| **aarch64** | The 64-bit ARM processor architecture — used by Jetson devices, Raspberry Pi 4/5, and Apple Silicon. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **systemd** | The init system and service manager on most modern Linux distributions — controls which services start at boot and monitors them. |
| **Docker** | A platform for running applications in isolated containers — portable, reproducible environments. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) to shape output quality. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) — zero drift means the system matches its spec exactly. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines over SSH. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Uvicorn** | A fast ASGI web server for Python — serves FastAPI applications in production. |
| **ASGI** | Asynchronous Server Gateway Interface

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:02 PM EST.*
