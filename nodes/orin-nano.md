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
- **qdrant** — Vector database storing embeddings for semantic search across the homelab's knowledge base.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantized) via FastAPI. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server that queries Qdrant for relevant context and assembles augmented prompts for downstream LLM inference.
- **raphael-mapper** — Entity/relation mapper that structures extracted knowledge into graph-compatible formats for graph-augmented code RAG.
- **otterwiki** — Lightweight wiki engine serving as the human-readable knowledge base; synced into Qdrant on every commit via `sync_rag`.
- **raphael-router** — Tier-0 fast-triage LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for quick intent classification and request routing.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) for the Great Sage voice profile.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt/` on the 465.8 GB NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, onnxruntime, soundfile, numpy)
- `/opt/raphael-rag/` — RAG API and Qdrant storage
  - `qdrant_storage/` — Persistent vector index data
  - `cache/` — Embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook deploys the full sensory and RAG stack:

1. **System deps** — Installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory scaffold** — Creates the `/opt/raphael-multimodal` and `/opt/raphael-rag` trees owned by `maynard`.
3. **Python venv** — Creates isolated virtualenv; installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged `kokoro-v1.0.onnx` and `voices-v1.0.bin` from ai-master.
5. **DSP config** — Writes mathematically fitted reverb/EQ parameters (`raphael_dsp.json`) with MSE loss of 0.201.
6. **Server scripts** — Deploys STT server with homelab vocabulary prompt; TTS server with Kokoro pipeline.

### Data Flow

```
Microphone → raphael-stt (:8001) → transcribed text
                                        ↓
OtterWiki (:8080) → sync_rag → Qdrant (:6333)
                                        ↓
raphael-rag (:8002) ← context retrieval ← query embedding
                                        ↓
raphael-router (:8085) → intent classification → tier dispatch
                                        ↓
raphael-tts (:8880) → spoken response audio
```

### Inter-Node Connectivity

- **NFS exports** (port 2049) allow `agx-orin` and `maynard-Z170N-Gaming-5` to mount Raphael's data directories.
- **Qdrant** (port 6333) is also mirrored on `agx-orin` for redundancy; `raphael-rag` on both nodes queries their local instance.
- **RAG sync** — OtterWiki commits trigger `sync_rag`, which re-embeds changed documents and upserts into Qdrant. Deleted document paths are sent during incremental sync to keep the index clean.

### Drift Status

All eight services show **zero drift**: defined state matches detected state. The `raphael-router` is detected running with `Qwen2.5-3B-Instruct-Q4_K_M.gguf` loaded on port 8085, fulfilling the planned tier-0-fast-triage-router role ahead of formal promotion from `future` to `defined`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SoC** | System on a Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — enables compact edge-AI deployment |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the 4

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:54 PM EST.*
