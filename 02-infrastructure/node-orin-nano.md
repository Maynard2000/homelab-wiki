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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. The TTS sidecar runs **Kokoro-82M** via ONNX runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Both run inside an isolated Python venv at `/opt/raphael-multimodal/venv`. The RAG stack stores vectors in Qdrant under `/opt/raphael-rag/qdrant_storage`.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG sidecars |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true`.

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP
├── venv/         # Isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

### System Dependencies

Installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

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

[Defined](/glossary#defined): **active** · [Detected](/glossary#detected): **active** · [Drift](/glossary#drift): **none**. All eight services are confirmed running and match their declared state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **NFS** | Network File System — lets one machine share folders over the network so others can read/write them. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM looks up relevant documents from a database before answering, reducing hallucinations. |
| **STT** | Speech-to-Text — converting spoken audio into written words (Whisper does this). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Kokoro does this). |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained models so they run fast on different hardware. |
| **DSP** | Digital Signal Processing — mathematical tweaks to audio (pitch, reverb, emphasis) to improve quality. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname like `orin-nano.home.lan`. |
| **aarch64** | The 64-bit ARM processor architecture used by Jetson boards (not x86 like typical PCs). |
| **GPU** | Graphics Processing Unit — a chip optimized for parallel math, used here for AI inference. |
| **systemd** | The init system on Linux that starts, stops, and monitors services as "units." |
| **Docker** | A platform that packages software into containers so it runs consistently anywhere. |
| **SSH** | Secure Shell — encrypted remote login protocol for administering machines over a network. |
| **Ansible** | An automation tool that uses YAML "playbooks" to configure servers without manual SSH commands. |
| **Drift** | The difference between what you declared a server should run and what it's actually running. |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (Qdrant is one). |
| **GGUF** | A file format for quantized (compressed) LLM models used by llama.cpp-based servers. |
| **Q4_K_M** | A quantization level — 4-bit weights with K-means grouping and medium overhead, balancing size vs. quality. |
| **int8** | 8-bit integer precision — a quantization method that reduces model size with minimal accuracy loss. |
| **FastAPI** | A modern Python web framework for building APIs quickly with automatic docs. |
| **Uvicorn** | A fast ASGI server that runs Python web apps like FastAPI in production. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:16 PM EST.*
