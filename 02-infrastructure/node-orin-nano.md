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

### Loaded Models

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### STT & TTS Sidecars

The `migrate-tier0-to-orin-nano.yml` playbook deploys two Python-based sidecars under `/opt/raphael-multimodal`:

- **STT (Speech-to-Text):** A FastAPI server using `faster-whisper` with the `small.en` model at int8 precision. It exposes `/v1/audio/transcriptions` and includes a homelab vocabulary prompt to improve recognition of proper nouns like "Raphael," "SeaweedFS," and "Tailscale."
- **TTS (Text-to-Speech):** Kokoro-82M via `kokoro-onnx`, with a custom DSP parameter file (`raphael_dsp.json`) containing tuned pitch, pre-emphasis, and reverb tap settings for the "Great Sage" voice character.

Both sidecars run in an isolated Python venv at `/opt/raphael-multimodal/venv` with dependencies including `fastapi`, `uvicorn`, `onnxruntime`, and `soundfile`.

### RAG & Mapper

The RAG service (`raphael-rag`, port 8002) provides retrieval-augmented generation APIs backed by the local Qdrant instance. The Mapper service (`raphael-mapper`, port 8003) handles AST-based repository and web contract mapping, deployed via `deploy_mapper.yml`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both playbooks target `hosts: orin-nano` with `become: true` (root privileges).

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # Whisper STT server
├── tts/kokoro/   # Kokoro-82M ONNX model + voices
├── venv/         # Isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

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

The node reports **zero drift** — all defined services are detected and running. The `tier-0-fast-triage-router` role remains in `future` status, excluded from drift calculations until promoted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting audio input into written text, typically via a transcription model. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access. |
| **aarch64** | 64-bit ARM architecture — the CPU instruction set used by the Jetson Orin Nano. |
| **GPU** | Graphics Processing Unit — a parallel processor used for accelerating ML inference. |
| **systemd** | The init system and service manager on modern Linux; controls which services start at boot. |
| **Docker** | A platform for running applications in isolated containers. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, portable across runtimes. |
| **int8** | 8-bit integer quantization — reducing model precision to save memory and speed up inference. |
| **Q4_K_M** | A GGUF quantization scheme (4-bit K-quant, medium) that compresses model weights while preserving quality. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. |
| **Venv** | Python virtual environment — an isolated directory with its own packages, preventing dependency conflicts. |
| **Uvicorn** | A fast ASGI server for running Python web applications (like FastAPI). |
| **ASGI** | Asynchronous Server Gateway Interface — the async Python web server standard. |

---
*Curated by Raphael from Git + RAG on 2026-12-23 05:33 PM EST.*
