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
- **qdrant** — Vector database storing embeddings for RAG retrieval; listens on `:6333`.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantization) via a FastAPI/Uvicorn server. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Uses a homelab vocabulary prompt to bias recognition toward technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server providing retrieval-augmented generation endpoints; queries Qdrant and returns relevant context chunks.
- **raphael-mapper** — Mapping/graph service for code-aware RAG (Graph-Augmented Code RAG pattern); assists in navigating codebase structure during retrieval.
- **otterwiki** — Lightweight wiki engine serving documentation at `:8080`; integrated into the `sync_rag` pipeline so wiki content is indexed into Qdrant on every commit.
- **raphael-router** — Tier-0 fast-triage LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port `:8085`. Performs lightweight intent classification to route requests to the appropriate tier (tier-0 fast triage → tier-1 tactician → tier-2 deep strategist).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap delay). Serves synthesized audio at `:8880`.

## Deployment & Wiring

### Ansible Playbook: `migrate-tier0-to-orin-nano.yml`

All services are provisioned via an Ansible playbook targeting `hosts: orin-nano` with `become: true`. Key deployment steps:

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (STT, TTS, venv) and `/opt/raphael-rag/` (Qdrant storage, cache) owned by user `maynard`.
3. **Python venv** — Isolated virtualenv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master to `/opt/raphael-multimodal/tts/kokoro/`.
5. **DSP configuration** — Writes `raphael_dsp.json` with mathematically fitted parameters (pitch_lift: 1.08, multi-tap delay gains, stereo width 6.8ms, MSE loss 0.201).
6. **Service code** — Deploys FastAPI server scripts for STT and TTS, each exposing `/health` and inference endpoints.

### Data Flow

```
Audio Input → raphael-stt (:8001) → Transcript
                                      ↓
User Query → raphael-router (:8085) → Intent Classification
                                      ↓
           → raphael-rag (:8002) → Qdrant (:6333) → Context Chunks
                                      ↓
           → LLM Tier (agx-orin or maynard) → Response
                                      ↓
           → raphael-tts (:8880) → Audio Output
```

### RAG Sync Pipeline

Recent commits show active RAG maintenance:
- `sync_rag` now includes OtterWiki content and syncs to Qdrant on every commit.
- Deleted document paths are sent during incremental sync to keep the vector store clean.
- `rag_search` stays inline when verified lessons match, avoiding redundant lookups.

### Network Topology

| Node | IP | Role in Flow |
|------|-----|--------------|
| `orin-nano` | `192.168.1.116` | STT, TTS, RAG, Router, Qdrant |
| `agx-orin` | (see inventory) | Tier-2 deep LLM (Qwen4-35B) |
| `maynard-Z170N-Gaming-5` | (see inventory) | Tier-1 fast LLM (qwen2.5-coder-7b) |

The Orin Nano acts as the **ingress/egress point** for voice and retrieval, while heavier LLM inference is offloaded to the AGX Orin (35B MoE model) or the GTX 1080 Ti node depending on task complexity.

### Drift Status

All eight services show **zero drift** — defined state matches detected state perfectly. The `raphael-router` is detected running with `Qwen2.5-3B-Instruct-Q4_K_M.gguf` loaded on `:8085`, confirming the tier-0 fast-triage role is operational despite being listed as "

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:23 AM EST.*
