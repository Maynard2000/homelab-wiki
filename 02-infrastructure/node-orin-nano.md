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

### STT & TTS Sidecars

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

The [TTS](/glossary#tts) sidecar uses **Kokoro-82M** ([ONNX](/glossary#onnx) format) with custom DSP parameters tuned for the "Great Sage" voice character:

| DSP Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

Both sidecars run in an isolated Python virtualenv at `/opt/raphael-multimodal/venv`.

## Deployment & Wiring

### Directory Layout

The deploy playbook (`migrate-tier0-to-orin-nano.yml`) creates this structure on NVMe:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # ONNX model + voices + DSP config
├── venv/         # isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

### Playbooks

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | STT, TTS, RAG sidecars |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both playbooks target `hosts: orin-nano` with `become: true` (root escalation). System dependencies installed include `python3-venv`, `ffmpeg`, `libsndfile1`, and `curl`. Python packages include `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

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

The node reports **zero drift** — all eight defined services are detected running, and the future role (`tier-0-fast-triage-router`) is already partially realized via the router service on port 8085.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before an LLM generates a response |
| **NFS** | Network File System — protocol for sharing files over a network |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, etc.) |
| **ONNX** | Open Neural Network Exchange — portable format for ML models |
| **MSE** | Mean Squared Error — a measure of how well a model's output matches the target |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **FQDN** | Fully Qualified Domain Name — complete hostname like `orin-nano.homelab.local` |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local inference |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-0** | The fastest, lowest-latency layer of the pipeline — handles routing/triage before deeper reasoning |
| **Sidecar** | A lightweight companion service running alongside a main application |
| **Venv** | Python virtual environment — isolated package space to avoid dependency conflicts |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:23 AM EST.*
