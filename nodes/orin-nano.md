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
- **qdrant** — Vector similarity database; stores embeddings for RAG retrieval. Data persisted under `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` (`small.en` model, int8 quantization). Accepts audio uploads at `/v1/audio/transcriptions` via FastAPI/Uvicorn. Includes a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-tts** — Text-to-speech sidecar powered by Kokoro-82M ONNX. Uses custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap delay for a tuned voice profile. Model and voice bundle staged from ai-master.
- **raphael-rag** — RAG API layer that queries Qdrant and assembles context for downstream LLM inference.
- **raphael-mapper** — Entity/concept mapping service supporting knowledge graph navigation.
- **otterwiki** — Lightweight Markdown wiki for homelab documentation.
- **raphael-router** — Lightweight LLM router currently running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast intent classification and request triage.

## Deployment & Wiring

### Ansible Playbook

All Tier-0 services are deployed via `migrate-tier0-to-orin-nano.yml`, which targets `hosts: orin-nano` with `become: true`. The playbook:

1. **Installs system dependencies** — `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Creates directory structure** under `/opt/raphael-multimodal` (STT, TTS, Kokoro) and `/opt/raphael-rag` (Qdrant storage, cache), owned by user `maynard`.
3. **Builds an isolated Python venv** at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, and audio libraries.
4. **Copies pre-staged Kokoro-82M ONNX model** and voice bundle from ai-master (`/tmp/kokoro-stage/`).
5. **Writes DSP configuration** (`raphael_dsp.json`) with mathematically fitted pitch, emphasis, and delay parameters.
6. **Deploys STT server** (`server.py`) with FastAPI endpoints and homelab vocabulary bias.

### Data Flow

```
Audio Input → raphael-stt (:8001) → Transcript
                                        ↓
                              raphael-router (:8085) → Intent/Triage
                                        ↓
                              raphael-rag (:8002) → Qdrant (:6333) → Context
                                        ↓
                              [Upstream LLM on agx-orin or maynard-Z170N]
                                        ↓
                              raphael-tts (:8880) → Audio Output
```

### Network & Ports

- All services bind to `192.168.1.116` on their respective ports.
- NFS export (port 2049) allows other homelab nodes to mount NVMe storage for shared data access.
- The router (port 8085) acts as the fast-path entry point, offloading quick classification before heavier inference on tier-1/tier-2 nodes.

### Drift Status

**Drift: none.** All eight defined services are detected running. The node's status is `active` with no divergence between operator intent and observed reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:32 AM EST.*
