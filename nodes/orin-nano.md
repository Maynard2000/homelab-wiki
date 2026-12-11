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

- **nfs-server** — Exports NVMe storage over NFS so other nodes can mount Raphael's data.
- **qdrant** — Vector similarity database; stores embeddings for RAG retrieval. Data lives under `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantized) via FastAPI. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. Includes a homelab vocabulary prompt to improve recognition of technical terms.
- **raphael-rag** — RAG API server that queries Qdrant for relevant context chunks and assembles them into prompts for downstream LLM tiers.
- **raphael-mapper** — Web contract mapper that parses and indexes API contracts and documentation. Deployed via `deploy_mapper.yml` Ansible playbook.
- **otterwiki** — Lightweight wiki engine for homelab documentation. Recent commits show it is now included in `sync_rag` so wiki content is indexed into Qdrant on every commit.
- **raphael-router** — Tier-0 fast-triage LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085. Performs lightweight intent classification to route requests to the appropriate tier (tier-1 on maynard, tier-2 on agx-orin).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Runs via FastAPI/Uvicorn.

## Deployment & Wiring

### Directory Layout

All services are deployed under two root directories on the NVMe:

- `/opt/raphael-multimodal/` — STT, TTS, and shared Python venv
- `/opt/raphael-rag/` — Qdrant storage, RAG API, and cache

### Ansible Playbooks

Two primary playbooks provision this node:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1), creates the directory tree, sets up an isolated Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro-82M ONNX model and voices bundle, writes DSP parameters, and deploys the STT and TTS FastAPI servers.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service.

### Data Flow

1. **Voice input** → raphael-stt (port 8001) transcribes audio → text flows to raphael-router (port 8085) for intent classification.
2. **Router** dispatches to tier-1 (`maynard-Z170N-Gaming-5` at 192.168.1.x) or tier-2 (`agx-orin`) for LLM inference.
3. **RAG retrieval** — raphael-rag (port 8002) queries qdrant (port 6333) for context. Content is synced from OtterWiki and other sources via `sync_rag` on every commit.
4. **Voice output** — LLM response text → raphael-tts (port 8880) synthesizes speech using Kokoro-82M with custom DSP.
5. **NFS export** (port 2049) — Other nodes mount Raphael's NVMe for shared data access.

### Recent Changes

- OtterWiki content is now included in `sync_rag` and Qdrant is synced on every commit.
- Deleted document paths are sent during incremental sync to keep the vector store clean.
- The harness uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) with 2-stage stall abort and ticket deduplication.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SoC** | System on a Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — key to the board's compact edge-AI form factor |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the 465 GB NVMe holds all model weights, vector DB data, and NFS exports |
| **NFS** | Network File System | Protocol for sharing the NVMe storage over the network so other nodes can access Raphael's data |
| **STT** | Speech-to-Text | Converts voice input to text using faster-whisper; the entry point for the voice pipeline |
| **TTS** | Text-to-Speech | Converts LLM text responses back to audio using Kokoro-82M; the output side of the voice pipeline |
| **RAG** | Retrieval-Augmented Generation | Technique that retrieves relevant context from a vector DB before generating a response — hosted here via Qdrant + raphael-rag |
| **AST** | Abstract Syntax Tree | Tree representation of code structure; raphael-mapper parses ASTs to index and map web contracts |
| **DSP** | Digital Signal Processing | Post-processing applied to TTS output (pitch, reverb, emphasis) to shape Raphael's voice character |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing the Kokoro TTS model to run efficiently on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:21 AM EST.*
