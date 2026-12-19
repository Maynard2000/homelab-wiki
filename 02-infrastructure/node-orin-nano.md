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

The router service currently holds one model in VRAM:

- **:8085** → `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Key Software Dependencies

Deployed via Ansible into `/opt/raphael-multimodal` with an isolated Python venv:

- **faster-whisper** — STT engine running `small.en` model at int8 precision
- **kokoro-onnx** — TTS engine using Kokoro-82M ONNX model with custom DSP parameters
- **FastAPI + Uvicorn** — async HTTP serving layer for all sidecar APIs
- **onnxruntime** — ONNX model inference backend
- **ffmpeg, libsndfile1** — audio codec and I/O libraries

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | Raphael AST Repo & Web Contract Mapper |

Both run with `become: true` (root escalation) and target `hosts: orin-nano`.

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates this structure on NVMe:

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP config
├── venv/         # isolated Python virtualenv
/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG API | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### TTS DSP Configuration

The Kokoro TTS sidecar uses a mathematically fitted DSP profile (`raphael_dsp.json`) with tuned pitch lift (1.08), pre-emphasis (0.085), and a three-tap delay filter for natural voice character.

### Systemd Units

All eight services run as systemd units with `state: enabled`, ensuring automatic start on boot. The detection scan confirms all are `running` with no drift between defined intent and observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for mapping and analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, delay) |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **GGUF** | GPT-Generated Unified Format — quantized model file format for llama.cpp inference |
| **NFS** | Network File System — protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — open format for ML models enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **STT** | Speech-to-Text — converting audio to written text (Whisper model) |
| **TTS** | Text-to-Speech — synthesizing voice audio from text (Kokoro model) |
| **VRAM** | Video RAM — GPU memory where model weights are loaded for fast inference |
| **int8** | 8-bit integer quantization — reduces model size/memory at minor accuracy cost |
| **Q4_K_M** | 4-bit K-quant Medium — GGUF quantization scheme balancing size vs. quality |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **Tier-0** | Fastest edge tier — handles quick routing/triage before escalating to heavier nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:19 PM EST.*
