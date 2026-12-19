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

The router runs a quantized 3B-parameter instruction-tuned model — small enough for real-time triage on the Orin Nano's GPU, yet capable of fast intent classification before forwarding heavier requests to tier-1 or tier-2 nodes.

### STT & TTS Sidecars

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via a FastAPI/Uvicorn application. It includes a homelab vocabulary prompt to bias transcription toward domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with a custom DSP parameter set (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, multi-tap delay, and stereo widening tuned for the "Great Sage" voice character.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro ONNX model & voices |
| `/opt/raphael-rag/` | RAG service root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache |

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory structure under `/opt/raphael-multimodal`, sets up an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies the pre-staged Kokoro-82M ONNX model and voices bundle, writes the DSP parameters, and deploys the STT server script.

2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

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

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node's status is **active** with **no drift** between defined and detected services — every declared unit is confirmed running.

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | none |

The future role `tier-0-fast-triage-router` is already partially realized: the `raphael-router` service is running on port 8085 with the Qwen2.5-3B model loaded, effectively performing fast triage before forwarding to heavier compute nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, EQ) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **NFS** | Network File System — a protocol for sharing files over a network (port 2049) |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in retrieved documents |
| **SSH** | Secure Shell — encrypted remote terminal access protocol |
| **STT** | Speech-to-Text — converting audio to written text (Whisper model) |
| **TTS** | Text-to-Speech — converting written text to spoken audio (Kokoro model) |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier-0** | The fastest, lowest-latency processing layer; handles routing and sensory I/O |
| **Tier-1** | Mid-weight inference layer (`maynard-Z170N-Gaming-5`) for tactical reasoning |
| **Tier-2** | Deep strategic reasoning layer (`agx-orin`) for large-model workloads |
| **Drift** | Discrepancy between defined (intended) state and detected (actual)

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:03 AM EST.*
