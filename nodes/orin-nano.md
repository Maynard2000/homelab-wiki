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
- **qdrant** — Vector database storing embeddings for RAG retrieval. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` (`small.en` model, int8 quantized) via a FastAPI/Uvicorn server. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to bias recognition toward technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server providing retrieval-augmented generation endpoints. Queries Qdrant for relevant document chunks and returns context for LLM consumption.
- **raphael-mapper** — Code/document mapping service that builds and maintains structural indexes of the codebase for graph-augmented code RAG.
- **otterwiki** — Lightweight Markdown wiki for homelab documentation. Recent commits added OtterWiki to `sync_rag` so wiki content is indexed into Qdrant on every commit.
- **raphael-router** — Tier-0 fast-triage LLM router running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (detected loaded model). Performs lightweight intent classification to route requests to the appropriate tier (tier-1 on maynard, tier-2 on agx-orin).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Serves synthesized audio at port 8880.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt` on the 465.8 GB NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`, `fastapi`, `uvicorn`
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector DB persistence
  - `cache/` — Embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook handles full provisioning:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
2. Creates the directory tree owned by user `maynard`
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv`
4. Pip-installs ML/audio packages into the venv
5. Copies pre-staged Kokoro-82M ONNX model and voices from `ai-master`
6. Writes DSP parameter JSON and STT server script
7. Enables all systemd units

### Data Flow

```
Microphone → raphael-stt (:8001) → transcript
                                      ↓
                              raphael-router (:8085)
                              [Qwen2.5-3B triage]
                                      ↓
                    ┌─────────────────┼─────────────────┐
                    ↓                 ↓                 ↓
            maynard (:8080)    agx-orin (:8080)   raphael-rag (:8002)
            [tier-1 fast]      [tier-2 deep]      [context retrieval]
                    │                 │                 │
                    └─────────────────┴─────────────────┘
                                      ↓
                              raphael-tts (:8880)
                              [Kokoro-82M speech]
                                      ↓
                                 Speaker
```

### RAG Sync Pipeline

Recent commits show the RAG indexing pipeline now includes:
- **OtterWiki** content synced into Qdrant on every commit
- **Deleted document paths** sent during incremental `sync_rag` to keep the vector store clean
- **Inline `rag_search`** retained when verified lessons match (avoids redundant lookups)

### Network

- Primary connectivity via `enP8p1s0` at 1000 Mb/s on `192.168.1.116`
- SSH accessible on the standard port (defined in inventory)
- NFS export on port 2049 allows other homelab nodes to mount Raphael's data directories
- All service ports (8001, 8002, 8003, 8080, 8085, 8880, 6333) are reachable on the local network

## Drift Status

**Zero drift.** All eight defined services are detected running. The `raphael-router` has a loaded model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) confirming the tier-0 fast-triage role is operational beyond its "future" designation in the role list.

---

## Learning

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:38 AM EST.*
