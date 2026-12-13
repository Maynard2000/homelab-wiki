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

The Raphael Router runs Qwen2.5-3B-Instruct quantized to Q4_K_M, providing fast local triage and intent classification before requests are forwarded to tier-1 or tier-2 nodes.

### Software Stack

The STT and TTS sidecars run inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`, with key packages:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, compute type `int8`)
- **kokoro-onnx** — Kokoro-82M TTS engine via ONNX Runtime
- **FastAPI + Uvicorn** — async HTTP serving for all sidecar endpoints

The RAG stack lives at `/opt/raphael-rag/` with dedicated `qdrant_storage` and `cache` subdirectories.

---

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 sensory stack deploy |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both run with `become: true` (root escalation) against the `orin-nano` host group.

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server.py
├── tts/
│   └── kokoro/   # ONNX model + voices + DSP params
├── venv/         # isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

All directories are owned by user `maynard` with mode `0755`.

### Key Deployment Steps (migrate-tier0-to-orin-nano.yml)

1. **System deps** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`
2. **Directory creation** — creates the full tree above on NVMe
3. **Python venv** — isolated environment at `/opt/raphael-multimodal/venv`
4. **Pip install** — FastAPI, uvicorn, faster-whisper, kokoro-onnx, onnxruntime, soundfile, numpy
5. **Model staging** — copies `kokoro-v1.0.onnx` and `voices-v1.0.bin` from ai-master
6. **DSP config** — writes `raphael_dsp.json` with fitted parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb)
7. **STT server** — deploys `server.py` with homelab vocabulary prompt for domain-specific transcription accuracy

### Port Map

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

The node reports **zero drift** — all defined services are detected as running, and no future services are pending. The `raphael-router` is confirmed active on port 8085 with the Qwen2.5-3B model loaded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — protocol allowing remote filesystem access over the network |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **Q4_K_M** | A 4-bit quantization scheme in GGUF that balances model size vs. quality |
| **RAG** | Retrieval-Augmented Generation — technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **STT** | Speech-to-Text — converting audio recordings into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Uvicorn** | A fast ASGI (async) HTTP server for Python web applications |
| **Venv** | Python virtual environment — an isolated directory with its own Python packages |
| **Zero drift** | State where all defined/intended services match observed running state exactly |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:10 AM EST.*
