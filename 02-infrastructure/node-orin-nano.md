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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage decisions at the edge.

### Directory Layout

The Tier-0 deployment creates the following structure on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro-82M TTS model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant vector data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

A dedicated virtualenv lives at `/opt/raphael-multimodal/venv` with these key packages:

- **faster-whisper** — optimized Whisper inference
- **kokoro-onnx** + **onnxruntime** — Kokoro-82M TTS via ONNX
- **FastAPI** + **Uvicorn** — async HTTP servers for all sidecars
- **soundfile**, **numpy** — audio I/O and numerical ops

System dependencies include `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, and `curl`.

### STT Configuration

The Whisper STT server uses model `small.en` with `device="auto"` and `compute_type="int8"` for maximum throughput on the Orin's GPU. A homelab vocabulary prompt primes the model for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

### TTS Configuration

Kokoro-82M runs with a custom DSP profile (`raphael_dsp.json`) containing tuned parameters:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Stereo width | 6.8 ms |
| MSE loss | 0.20101 |

The DSP uses a 3-tap delay filter at 8.0, 15.5, and 24.0 ms with gains 0.315, 0.2163, and 0.1275.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack (STT, TTS, RAG, Qdrant). Installs system packages, creates directory structure, sets up the Python venv, copies Kokoro model files from `ai-master`, and writes server scripts.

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

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, etc.), all in `enabled` state. The node reports **zero drift** between defined and detected services — every declared unit is confirmed running.

### Inventory Registration

The node is registered (`registered: true`) in `profile_infra.yaml` with endpoint details (IP, SSH port, FQDN) sourced from the central inventory at `~/homelab-iac/inventory.json`. The IaC repo snapshot date is `2026-12-03T13:50:21Z`.

### Pipeline Position

In the Raphael request flow, orin-nano is the **entry point**: voice arrives → STT transcribes → Router triages (Qwen2.5-3B) → request forwarded to tier-1 (`maynard-Z170N-Gaming-5`) or tier-2 (`agx-orin`) for deep reasoning → TTS synthesizes the response back through orin-nano.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, filtering) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | A quantized model file format optimized for llama.cpp inference |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/playbooks instead of manual setup |
| **MSE

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:52 PM EST.*
