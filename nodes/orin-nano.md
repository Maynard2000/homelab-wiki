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
- **qdrant** — Vector similarity database; stores embeddings for retrieval-augmented generation. Data lives under `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en`, int8 quantization) via FastAPI. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of infrastructure terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server that queries Qdrant and assembles context windows for LLM inference.
- **raphael-mapper** — Entity/concept mapper service for knowledge graph construction.
- **otterwiki** — Lightweight Markdown wiki for homelab documentation.
- **raphael-router** — Fast intent-classification LLM router. Currently loaded model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice profile.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt` on the 465 GB NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv (faster-whisper, kokoro-onnx, FastAPI, uvicorn)
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector data
  - `cache/` — Embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook handles full provisioning:

1. Installs system dependencies (ffmpeg, libsndfile1, python3-venv)
2. Creates the directory structure above
3. Builds an isolated Python venv with faster-whisper, kokoro-onnx, onnxruntime, FastAPI, and uvicorn
4. Copies pre-staged Kokoro-82M ONNX model and voices from ai-master
5. Writes the custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted reverb and pitch settings
6. Deploys the STT server script with homelab vocabulary prompt
7. Enables all systemd units

### Data Flow

```
Audio Input → raphael-stt (:8001) → Transcript
                                      ↓
                              raphael-rag (:8002) ←→ qdrant (:6333)
                                      ↓
                              Context Window → LLM Tier (router/agx-orin/maynard)
                                      ↓
                              Response Text → raphael-tts (:8880) → Audio Output
```

The router (`raphael-router`, :8085) sits upstream as a fast triage layer, classifying intent before dispatching to heavier tiers. NFS export (:2049) allows other homelab nodes to access Raphael's knowledge base and media files directly.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:43 PM EST.*
