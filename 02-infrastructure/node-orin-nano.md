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

The Tier-0 services are deployed under two root directories on NVMe storage:

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT, TTS, and shared venv |
| `/opt/raphael-rag/` | RAG API, Qdrant storage, cache |

All directories are owned by user `maynard` with mode `0755`.

### Python Environment

A dedicated virtualenv at `/opt/raphael-multimodal/venv` isolates the STT and TTS sidecars. Key packages installed:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, compute type `int8`)
- **kokoro-onnx** + **onnxruntime** — Kokoro-82M TTS engine
- **FastAPI** + **Uvicorn** — HTTP serving layer
- **soundfile**, **numpy** — audio I/O and math

System dependencies include `ffmpeg`, `libsndfile1`, `python3-venv`, and `curl`.

### STT Server (`raphael-stt`, port 8001)

The STT sidecar exposes a FastAPI app at `/opt/raphael-multimodal/stt/server.py`. It loads `small.en` with device auto-detection and int8 quantization. A homelab vocabulary prompt primes Whisper for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). Endpoints:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

### TTS Server (`raphael-tts`, port 8880)

Kokoro-82M ONNX model and voices bundle are pre-staged from `ai-master` and copied to `/opt/raphael-multimodal/tts/kokoro/`. A custom DSP configuration (`raphael_dsp.json`) applies tuned parameters:

| Parameter | Value |
|---|---|
| Pitch lift | 1.08 |
| Pre-emphasis | 0.085 |
| Reverb taps (ms) | 8.0, 15.5, 24.0 |
| Reverb gains | 0.315, 0.216, 0.128 |
| Stereo width (ms) | 6.8 |
| MSE loss | 0.201 |

### RAG & Mapper

The RAG API (`raphael-rag`, port 8002) and AST Repo & Web Contract Mapper (`raphael-mapper`, port 8003) are deployed via the `deploy_mapper.yml` Ansible playbook targeting `hosts: orin-nano` with `become: true`. Qdrant vector storage lives at `/opt/raphael-rag/qdrant_storage/`.

### Ansible Playbooks

| Playbook | Target |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack (STT, TTS, RAG) |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

Both playbooks use `become: true` for root-level operations and target the `orin-nano` host group.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them as if local. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for programmatic analysis. |
| **DSP** | Digital Signal Processing — mathematical operations applied to audio (pitch, reverb, emphasis) to shape sound quality. |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained ML models that can run across different hardware and runtimes. |
| **MSE** | Mean Squared Error — a metric measuring average squared difference between predicted and actual values; lower is better. |
| **Q4_K_M** | A quantization scheme for GGUF models — 4-bit weights with K-quant mixed precision, balancing size and quality. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized language models. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles quick triage and sensory I/O before escalating to heavier nodes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:51 PM EST.*
