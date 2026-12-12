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
| **IP** | `orin-nano` (`192.168.1.116`) |
| **BIOS** | 36.4.4 (L4T-based, dated 2025-06-16) |

## Roles

| Role | Status | Meaning |
|------|--------|---------|
| **sensory-hub** | defined & detected | Ingests audio; handles STT and TTS for the Raphael voice pipeline |
| **memory-rag-host** | defined & detected | Hosts Qdrant vector DB and RAG API for retrieval-augmented generation |
| **tier-0-fast-triage-router** | future (planned) | Lightweight first-pass LLM router for quick intent classification |

## Installed Services

Eight services are defined, enabled, and confirmed running with zero drift:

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
- **qdrant** — Vector similarity search engine. Stores embeddings for RAG retrieval. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running **faster-whisper** (`small.en` model, int8 quantized). Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, etc.).
- **raphael-rag** — RAG API server. Queries Qdrant for relevant document chunks and assembles context for LLM inference.
- **raphael-mapper** — Entity/concept mapper that enriches RAG results with structured knowledge links.
- **otterwiki** — Lightweight wiki engine. Serves as the human-readable knowledge base that feeds into `sync_rag` for embedding ingestion.
- **raphael-router** — Fast triage LLM running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085. Performs lightweight intent classification before routing requests to heavier tier-1 or tier-2 models.
- **raphael-tts** — Text-to-speech sidecar using **Kokoro-82M** (ONNX format). Applies custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) for the "Great Sage" voice profile.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are deployed via the `migrate-tier0-to-orin-nano.yml` Ansible playbook:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv with all dependencies
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector data
  - `cache/` — Embedding and query cache

### Data Flow

1. **Voice input** → `raphael-stt` (port 8001) transcribes audio → text sent to `raphael-router` (port 8085) for intent classification → routed to appropriate LLM tier.
2. **Knowledge retrieval** → `raphael-rag` (port 8002) queries `qdrant` (port 6333) for relevant chunks → context assembled and passed to LLM.
3. **Knowledge ingestion** → `otterwiki` (port 8080) content is synced via `sync_rag` (incremental, sends deleted document paths) → embeddings stored in Qdrant on every commit.
4. **Voice output** → LLM response text → `raphael-tts` (port 8880) synthesizes speech with Great Sage DSP → audio streamed back.

### Dependencies Installed

- System: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Python (in venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`

### Recent Changes

- **sync_rag enhancements**: Now includes OtterWiki in sync scope and sends deleted document paths during incremental sync to keep Qdrant in sync with wiki edits.
- **raphael-router model**: Confirmed running Qwen2.5-3B-Instruct-Q4_K_M.gguf — a small, fast model suitable for tier-0 triage on edge hardware.
- **Drift status**: None — all eight defined services are detected and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SoC** | System on a Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — enables compact edge AI |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the 465 GB NVMe drive holds all RAG data and models |
| **NFS** | Network File System | Protocol for sharing storage over the network; lets other nodes access orin-nano's data |
| **RAG** | Retrieval-Augmented Generation | Pattern where an LLM retrieves relevant documents before generating a response — the core purpose of this node |
| **STT** | Speech-to-Text | Converting audio to text; handled by faster-whisper on this node |
| **TTS** | Text-to-Speech | Converting text to audio; handled by Kokoro-82M with custom DSP |
| **DSP** | Digital Signal Processing | Audio post-processing (pitch, reverb, emphasis) applied to TTS output for the Great Sage voice |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing inference across hardware; used for Kokoro TTS |
| **LLM** | Large Language Model | The AI models that

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:12 PM EST.*
