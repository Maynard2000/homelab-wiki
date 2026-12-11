# Node Deep-Dive: orin-nano

## Hardware Profile

The Orin Nano is an NVIDIA Jetson Orin NX Engineering Reference Developer Kit — a compact edge-AI board serving as the homelab's **sensory hub** and **memory/RAG host**.

| Spec | Value |
|------|-------|
| **SoC** | NVIDIA Jetson Orin NX |
| **Architecture** | aarch64 |
| **CPU** | 8× Cortex-A78AE @ 1984 MHz |
| **GPU** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 465.8 GB FLEXXON PCIe M.2 NVMe |
| **Ethernet** | Realtek RTL8111/8168 @ 1000 Mb/s (`enP8p1s0`) |
| **Wi-Fi** | Realtek RTL8822CE 802.11ac (present, currently down) |
| **IP** | 192.168.1.116 |
| **BIOS** | 36.4.4 (L4T-based, dated 2025-06-16) |

## Roles

| Role | Status | Meaning |
|------|--------|---------|
| **sensory-hub** | defined & detected | Ingests audio; handles STT and TTS for the Raphael voice pipeline |
| **memory-rag-host** | defined & detected | Hosts Qdrant vector DB and RAG API for retrieval-augmented generation |
| **tier-0-fast-triage-router** | future (planned) | Lightweight first-pass LLM router for quick intent classification |

## Installed Services

Eight services are defined, enabled, and confirmed running:

| Service | Port | Systemd Unit |
|---------|------|-------------|
| **nfs-server** | 2049 | `nfs-kernel-server.service` |
| **qdrant** | 6333 | `qdrant.service` |
| **raphael-stt** | 8001 | `raphael-stt.service` |
| **raphael-rag** | 8002 | `raphael-rag.service` |
| **raphael-mapper** | 8003 | `raphael-mapper.service` |
| **otterwiki** | 8080 | `otterwiki.service` |
| **raphael-router** | 8085 | `raphael-router.service` |
| **raphael-tts** | 8880 | `raphael-tts.service` |

### Service Details

- **nfs-server** — Exports NVMe storage over NFS so other nodes can mount Raphael's data directories.
- **qdrant** — Vector similarity database storing embeddings for semantic search across the homelab's knowledge base.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantised) via FastAPI/Uvicorn. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms.
- **raphael-rag** — RAG API server providing retrieval-augmented generation endpoints. Queries Qdrant for relevant context chunks and assembles prompts for downstream LLM tiers.
- **raphael-mapper** — Mapping/graph service for code and document relationship traversal (Graph-Augmented Code RAG pattern).
- **otterwiki** — Lightweight wiki for homelab documentation; content is synced into Qdrant via `sync_rag` on every commit.
- **raphael-router** — Tier-0 fast-triage LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085. Performs quick intent classification to route requests to the appropriate tier (tier-1 on maynard or tier-2 on agx-orin).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) for the Great Sage voice profile.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt/` on the 465 GB NVMe:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — isolated Python virtualenv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, onnxruntime, soundfile, numpy)
- `/opt/raphael-rag/` — RAG API and Qdrant data
  - `qdrant_storage/` — Qdrant persistence directory
  - `cache/` — embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook handles full provisioning:

1. Installs system packages (ffmpeg, libsndfile1, python3-venv, curl)
2. Creates the directory tree owned by user `maynard`
3. Builds the Python venv and installs ML/audio dependencies
4. Copies pre-staged Kokoro ONNX model and voices from ai-master
5. Writes DSP parameters and server scripts
6. Enables all systemd units

### Data Flow

```
Microphone → raphael-stt (:8001) → transcript
                                      ↓
OtterWiki (:8080) → sync_rag → Qdrant (:6333)
                                      ↓
raphael-rag (:8002) ← context query ← raphael-router (:8085)
                                      ↓
                        tier-1 (maynard) or tier-2 (agx-orin)
                                      ↓
raphael-tts (:8880) → audio response
```

### Recent Changes (from Git)

- **sync_rag** now includes OtterWiki content and sends deleted document paths during incremental syncs
- **raphael-router** uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- Watchdog hardened with 2-stage stall abort and ticket deduplication

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|----------|-----------|---------------------|
| **SoC** | System on a Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — enables compact edge AI |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; 465 GB NVMe holds all model weights and vector data |
| **STT** | Speech-to-Text | Converts voice input to text for Raphael's pipeline |
| **TTS** | Text-to-Text | Converts Raphael's responses to spoken audio |
| **RAG** | Retrieval-Augmented Generation | Fetches relevant documents before LLM inference to reduce hallucination |
| **NFS** | Network File System | Lets other homelab nodes mount orin-nano's storage remotely |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Kokoro-82M to run on ARM without PyTorch |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb) applied to TTS output for voice characterisation |
| **MoE** | Mixture of Experts | Architecture used by larger models on other tiers (not on orin-nano itself) |
| **KV-cache** | Key-Value Cache | GPU memory storing attention keys/values during LLM inference |
| **IaC** | Infrastructure as Code | Ansible playbooks and YAML profiles define this node's entire configuration declaratively |
| **aarch64** | 64-bit ARM Architecture | The CPU instruction set; differs from x86_64 nodes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:24 PM EST.*
