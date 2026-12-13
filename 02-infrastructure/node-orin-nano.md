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

### Software Stack

The STT and TTS sidecars run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`, installed via Ansible. Key packages include:

- **faster-whisper** — optimized Whisper inference for STT
- **kokoro-onnx** — Kokoro-82M TTS engine via ONNX Runtime
- **FastAPI + Uvicorn** — async HTTP servers for all sidecars
- **ffmpeg, libsndfile1** — system-level audio codecs

The RAG subsystem lives at `/opt/raphael-rag` with dedicated `qdrant_storage` and `cache` subdirectories.

---

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 deploy: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper service |

Both run with `become: true` (root escalation) and target `hosts: orin-nano`.

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server.py
├── tts/
│   └── kokoro/   # kokoro-v1.0.onnx, voices-v1.0.bin, raphael_dsp.json
├── venv/         # isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

All directories are owned by user `maynard` with mode `0755`.

### STT Server Details

The faster-whisper server (`/opt/raphael-multimodal/stt/server.py`) loads the `small.en` model with `device="auto"` and `compute_type="int8"` for GPU-accelerated quantized inference. It exposes:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

A homelab vocabulary prompt primes Whisper with domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.) to improve recognition accuracy.

### TTS Configuration

Kokoro-82M runs with custom DSP parameters written to `raphael_dsp.json`:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Reverb taps | 8.0, 15.5, 24.0 ms |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

These "mathematically fitted" DSP parameters shape the voice character for the Great Sage persona.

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

All services are managed as systemd units with `state: enabled`, ensuring automatic restart on boot and crash recovery.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used by the Mapper for parsing source files |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, reverb, emphasis) applied to TTS output |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **IaC** | Infrastructure as Code — managing servers declaratively via YAML/Ansible rather than manual setup |
| **MSE** | Mean Squared Error — a loss metric quantifying how well DSP parameters match the target voice profile |
| **NFS** | Network File System — a protocol for sharing directories over the network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across runtimes |
| **Q4_K_M** | A 4-bit quantization scheme balancing model size and quality for llama.cpp |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with vector-searched context from a database |
| **SOC** | System on Chip — the integrated processor/memory/GPU package (e.g., Jetson Orin) |
| **STT** | Speech-to-Text — converting audio input into transcribed text (Whisper model) |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:05 AM EST.*
