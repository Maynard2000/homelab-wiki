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
- **qdrant** — Vector database storing embeddings for RAG retrieval; listens on port 6333.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantized) via FastAPI/Uvicorn. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to bias recognition toward technical terms (Raphael, SeaweedFS, Qdrant, etc.).
- **raphael-rag** — RAG API server providing retrieval-augmented generation endpoints; queries Qdrant for relevant context before passing to LLM tiers.
- **raphael-mapper** — Mapping/graph service on port 8003; supports Graph-Augmented Code RAG architecture for code-aware retrieval.
- **otterwiki** — Lightweight wiki engine on port 8080; serves as the homelab's knowledge base and is synced to Qdrant on every commit via `sync_rag`.
- **raphael-router** — Tier-0 fast triage router running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085. Performs lightweight intent classification to route requests to the appropriate LLM tier (tier-1 on maynard, tier-2 on agx-orin).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Serves synthesized audio on port 8880.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt` on the 465.8 GB NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv with fastapi, uvicorn, faster-whisper, kokoro-onnx, onnxruntime
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector data persistence
  - `cache/` — Embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook deploys the full sensory and RAG stack:

1. **System deps** — Installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory creation** — Creates the `/opt/raphael-multimodal` and `/opt/raphael-rag` trees owned by user `maynard`.
3. **Python venv** — Creates isolated venv; installs `fastapi`, `uvicorn[standard]`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model and voices from `ai-master` staging path.
5. **DSP config** — Writes mathematically fitted DSP parameters (pitch lift 1.08, 3-tap reverb, stereo delay 6.8ms).
6. **Service scripts** — Deploys STT server with homelab vocabulary bias prompt.

### Data Flow

```
Microphone → raphael-stt (:8001) → transcript
                                      ↓
                              raphael-router (:8085)
                              [Qwen2.5-3B triage]
                                      ↓
                    ┌─────────────────┼─────────────────┐
                    ↓                                   ↓
         maynard llama-server (:8080)        agx-orin llama-server (:8080)
         [tier-1: qwen2.5-coder-7b]         [tier-2: Qwen4-35B-A3B]
                    ↓                                   ↓
         raphael-rag (:8002) ←→ qdrant (:6333) ←→ otterwiki (:8080)
                    ↓
         raphael-tts (:8880) → Speaker
```

The `sync_rag` pipeline (recent commits) ensures OtterWiki content and deleted document paths are incrementally synced to Qdrant on every commit, keeping the vector store fresh.

### Network & Ports Summary

| Node | IP | Key Ports Used |
|------|----|----------------|
| `orin-nano` | `192.168.1.116` | 2049, 6333, 8001–8003, 8080, 8085, 8880 |
| `maynard-Z170N-Gaming-5` | (tier-1) | 8080 (llama-server) |
| `agx-orin` | (tier-2) | 6333, 8002, 8080 |

All services run

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:49 AM EST.*
