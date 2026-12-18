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

### Key Software Stack

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The TTS sidecar uses **Kokoro-82M** in ONNX format with a custom DSP profile (`raphael_dsp.json`) containing mathematically fitted parameters: pitch lift of 1.08, pre-emphasis of 0.085, and a three-tap delay filter tuned for an MSE loss of 0.201.

The RAG stack anchors on **Qdrant** for vector storage with a dedicated `raphael-rag` API service.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploys STT, TTS, RAG, and Qdrant |
| `deploy_mapper.yml` | Deploys AST Repo & Web Contract Mapper |

Both target `hosts: orin-nano` with `become: true` (root escalation).

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS + models |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache |

All directories are owned by user `maynard`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` hosts all ML dependencies: `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, and `numpy`. System packages installed include `ffmpeg`, `libsndfile1`, `python3-venv`, and `python3-pip`.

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

**Drift: none.** All eight defined services are detected as running. The node's status is fully aligned between intent (`defined: active`) and observed reality (`detected: active`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses by fetching relevant context from a vector database before generation |
| **RAG Host** | The node that runs the vector database and retrieval API for RAG workflows |
| **Sensory Hub** | The node responsible for ingesting raw sensory input (voice, text) and routing it into the pipeline |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick triage/routing decisions |
| **Tier-1** | Mid-tier inference node for tactical reasoning (here: `maynard-Z170N-Gaming-5`) |
| **Tier-2** | Deep strategic reasoning tier for large models (here: `agx-orin`) |
| **NFS** | Network File System — protocol for sharing files over a network |
| **Qdrant** | An open-source vector similarity search engine used as the RAG memory store |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, filters, emphasis) |
| **MSE** | Mean Squared Error — a metric measuring how well a model's output matches a target |
| **INT8** | 8-bit integer quantization — reduces model size and speeds inference at minor accuracy cost |
| **GGUF** | A model file format optimized for llama.cpp inference engines |
| **Drift** | Discrepancy between defined intent and detected reality in the IaC state model |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host |
| **NVMe** | Non-Volatile Memory Express —

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:52 PM EST.*
