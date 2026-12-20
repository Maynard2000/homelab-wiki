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

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for technical terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). The TTS sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. Both run inside an isolated Python venv at `/opt/raphael-multimodal/venv`.

## Deployment & Wiring

### Directory Layout

The Ansible playbook `migrate-tier0-to-orin-nano.yml` provisions the following structure on NVMe:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model & voices |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |
| `/opt/raphael-rag/cache/` | RAG cache layer |

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`. Python packages installed into the venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 deploy |
| `deploy_mapper.yml` | `orin-nano` | AST Repo & Web Mapper |

Both playbooks run with `become: true` (root escalation) and target the `orin-nano` host group. The migration playbook stages Kokoro ONNX model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) from `/tmp/kokoro-stage/` on the control node.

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

**Drift: none.** All eight defined services are detected as running. The node's status is `active` across defined and detected states, with the future state targeting `high-speed-router`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM answers by fetching relevant documents from a vector store before generating a response |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories over the network |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across different runtimes |
| **GGUF** | A quantized model file format used by llama.cpp for efficient local LLM inference |
| **Q4_K_M** | A 4-bit quantization scheme balancing model size vs. quality |
| **INT8** | 8-bit integer precision — reduces memory/compute at slight quality cost |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `orin-nano.homelab.local`) |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **Tier-0** | The fastest, lowest-latency layer of the pipeline — handles routing and sensory I/O before heavier nodes engage |
| **Venv** | Python virtual environment — an isolated directory with its own packages, preventing dependency conflicts |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:34 AM EST.*
