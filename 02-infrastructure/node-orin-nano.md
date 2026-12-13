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

The Raphael Router runs Qwen2.5-3B-Instruct quantized to Q4_K_M, providing fast local triage and intent classification without round-tripping to tier-1 or tier-2 nodes.

---

## Deployment & Wiring

### Directory Layout

The Tier-0 deployment playbook (`migrate-tier0-to-orin-nano.yml`) provisions the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS + DSP |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB persistence |
| `/opt/raphael-rag/cache/` | Retrieval cache |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

An isolated virtualenv at `/opt/raphael-multimodal/venv` hosts the inference stack:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, int8 quantization)
- **kokoro-onnx** + **onnxruntime** — lightweight TTS via ONNX export
- **FastAPI** + **Uvicorn** — async HTTP serving for all sidecars

System dependencies installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### STT Server

The STT sidecar (`server.py`) exposes:

- `GET /health` — liveness probe returning node name and model
- `POST /v1/audio/transcriptions` — accepts audio file upload, returns transcription

A **homelab vocabulary prompt** is baked in to bias Whisper toward domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.), reducing hallucination on technical jargon.

### TTS & DSP

Kokoro-82M runs with a custom DSP profile (`raphael_dsp.json`) tuned for the "Great Sage" voice character:

- Pitch lift: 1.08×
- Pre-emphasis: 0.085
- Multi-tap reverb (3 taps, 8–24 ms)
- Stereo widening: 6.8 ms

Model weights (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are pre-staged from `ai-master` and copied during deployment.

### Ansible Playbooks

| Playbook | Target | Function |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack deploy |
| `deploy_mapper.yml` | `orin-nano` | AST Repo & Web Contract Mapper |

Both playbooks use `become: true` for privileged operations and target the `orin-nano` host group.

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

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **NFS** | Network File System — protocol for sharing directories over the network |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM fetches relevant documents from a vector DB before answering |
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to spoken audio |
| **DSP** | Digital Signal Processing — post-processing audio (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — open format for running ML models across runtimes |
| **GGUF** | File format for llama.cpp models; stores quantized weights + metadata |
| **Q4_K_M** | 4-bit quantization scheme balancing size and quality in GGUF models |
| **INT8** | 8-bit integer quantization — reduces model size/speed tradeoff vs float32 |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **NVMe** | Non-Volatile Memory Express — high-speed SSD interface |
| **Drift** | Difference between defined (desired) state and detected (actual) state |
| **Sidecar** | A lightweight companion service running alongside a primary service |
| **Tier-0** | The fastest, lowest-latency compute tier — handles routing and sensory I/O |
| **Tier-1** | Mid-tier node for fast tactical inference (maynard-Z170N-Gaming-5) |
| **Tier-2**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:50 AM EST.*
