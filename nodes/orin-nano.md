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
- **qdrant** — Vector similarity database; stores embeddings for RAG retrieval across the homelab.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` (`small.en` model, int8 quantization) via FastAPI/Uvicorn. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Served via FastAPI on port 8880.
- **raphael-rag** — RAG API layer that queries Qdrant and assembles context for LLM inference.
- **raphael-mapper** — Entity/concept mapping service for knowledge graph operations.
- **otterwiki** — Lightweight Markdown wiki for homelab documentation.
- **raphael-router** — Lightweight LLM router currently running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast intent classification and request triage.

## Deployment & Wiring

All services are deployed via the Ansible playbook `migrate-tier0-to-orin-nano.yml`, which targets `hosts: orin-nano` with `become: true`.

### Directory Layout

```
/opt/raphael-multimodal/       # STT + TTS root
├── venv/                      # Isolated Python virtualenv
├── stt/server.py              # faster-whisper FastAPI app
├── tts/kokoro/                # Kokoro-82M ONNX model + voices
│   ├── kokoro-v1.0.onnx
│   ├── voices-v1.0.bin
│   └── raphael_dsp.json       # Custom DSP parameters
/opt/raphael-rag/              # RAG root
├── qdrant_storage/            # Qdrant data directory
└── cache/                     # RAG cache
```

### Python Environment

A dedicated virtualenv at `/opt/raphael-multimodal/venv` isolates all ML dependencies:

- `faster-whisper` — Optimized Whisper inference
- `kokoro-onnx` + `onnxruntime` — TTS model runtime
- `fastapi` + `uvicorn[standard]` — HTTP serving
- `python-multipart`, `soundfile`, `numpy` — Audio I/O

### System Dependencies

Installed via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.

### Data Flow

1. **Voice input** → `raphael-stt` (:8001) transcribes audio → text sent to LLM tier
2. **LLM response** → `raphael-tts` (:8880) synthesizes speech → audio output
3. **Context retrieval** → `raphael-rag` (:8002) queries `qdrant` (:6333) for relevant documents
4. **Request routing** → `raphael-router` (:8085) classifies intent before dispatching to appropriate LLM tier
5. **Storage sharing** → `nfs-server` (:2049) exports NVMe for cross-node data access

### Drift Status

**Drift: none.** All eight defined services are detected as running. The `raphael-router` is confirmed loaded with `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:39 AM EST.*
