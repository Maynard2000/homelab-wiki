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

The router runs a quantized 3B-parameter instruct model — small enough for the Orin Nano's edge GPU yet capable of fast intent classification and request triage before forwarding heavier workloads upstream.

### STT & TTS Sidecars

The STT sidecar runs **faster-whisper** with the `small.en` model at `int8` precision, exposed via a FastAPI/Uvicorn server on port 8001. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).

The TTS sidecar uses **Kokoro-82M** (ONNX format) on port 8880, with a custom DSP parameter set (`raphael_dsp.json`) containing pitch-lift, pre-emphasis, and multi-tap reverb gains tuned for the homelab's voice persona.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

**`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack:

- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
- Creates directory structure under `/opt/raphael-multimodal` (STT, TTS) and `/opt/raphael-rag` (Qdrant storage, cache)
- Builds an isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI
- Copies pre-staged Kokoro-82M ONNX model and voices bundle from `ai-master`
- Writes the STT server script and DSP configuration

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (port 8003).

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model + DSP |
| `/opt/raphael-rag/` | RAG API + Qdrant storage |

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

All services are managed as systemd units with `state: enabled`, ensuring they survive reboots. The node reports **zero drift** between defined intent and detected reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (pitch, reverb, emphasis) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **NFS** | Network File System — protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models |
| **RAG** | Retrieval-Augmented Generation — technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **Venv** | Python virtual environment — an isolated directory with its own packages |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline (edge triage) |
| **Tier-1** | Mid-tier inference node (fast tactical reasoning) |
| **Tier-2** | Deep strategic reasoning node (large models, heavy compute) |
| **Drift** | Discrepancy between defined intent and detected reality on a node |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:10 AM EST.*
