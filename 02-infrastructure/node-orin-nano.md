# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. A custom DSP parameter file (`raphael_dsp.json`) applies tuned pitch lift, pre-emphasis, and multi-tap delay gains for the "Great Sage" voice character.

The RAG stack uses **Qdrant** as the vector database with local storage at `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Directory Structure

All Tier-0 services are deployed under `/opt/raphael-multimodal` with the following layout:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/stt` | STT server code |
| `/opt/raphael-multimodal/tts/kokoro` | Kokoro model & voices |
| `/opt/raphael-multimodal/venv` | Isolated Python venv |
| `/opt/raphael-rag` | RAG API root |
| `/opt/raphael-rag/qdrant_storage` | Vector DB data |

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs packages (faster-whisper, kokoro-onnx, FastAPI, uvicorn), copies the Kokoro ONNX model and voices bundle, writes DSP parameters, and deploys the STT server script.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on port 8003.

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

Python packages (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

All eight defined services are confirmed running. The future role `tier-0-fast-triage-router` is planned but not yet active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text. Here, powered by faster-whisper. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. Here, powered by Kokoro-82M. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them remotely. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `orin-nano.local`). |
| **aarch64** | The 64-bit ARM processor architecture, used by the Jetson Orin Nano's CPU. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Docker** | A platform for running applications in isolated containers, portable across systems. |
| **systemd** | The init system and service manager on Linux — responsible for starting, stopping, and monitoring daemons. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio signals (pitch, reverb, equalization). |
| **AST** | Abstract Syntax Tree — a tree representation of code structure, used by the Mapper for code analysis. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Tier-0** | The fastest, lightest inference tier — small models for quick routing and sensory tasks before escalating to heavier tiers. |
| **Ansible** | An

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:59 AM EST.*
