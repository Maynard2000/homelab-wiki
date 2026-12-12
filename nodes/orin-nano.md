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
- **raphael-stt** — Speech-to-text sidecar using faster-whisper (`small.en` model, int8 quantization). Accepts audio via `/v1/audio/transcriptions` and returns transcribed text. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, etc.).
- **raphael-rag** — RAG API server handling document ingestion, chunking, embedding, and retrieval queries against Qdrant.
- **raphael-mapper** — Code/document mapping service for Graph-Augmented Code RAG workflows.
- **otterwiki** — Markdown-based wiki for homelab documentation; synced to Qdrant on every commit via `sync_rag`.
- **raphael-router** — Lightweight LLM router running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for fast intent classification and request triage.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap delay) for the "Great Sage" voice profile.

## Deployment & Wiring

### Directory Structure

All services are deployed under `/opt/raphael-multimodal` and `/opt/raphael-rag` on the NVMe drive:

```
/opt/raphael-multimodal/
├── stt/           # faster-whisper STT server
├── tts/
│   └── kokoro/    # Kokoro-82M ONNX model + voices + DSP config
└── venv/          # Isolated Python virtualenv

/opt/raphael-rag/
├── qdrant_storage/  # Qdrant vector DB persistence
└── cache/           # Embedding and retrieval cache
```

### Python Environment

A dedicated virtualenv at `/opt/raphael-multimodal/venv` isolates STT/TTS dependencies:

- **faster-whisper** — Optimized Whisper implementation for STT
- **kokoro-onnx** — Kokoro TTS model runtime
- **onnxruntime** — ONNX model inference engine
- **FastAPI + Uvicorn** — Async HTTP servers for STT/TTS APIs
- **soundfile, numpy** — Audio processing utilities

### Model Files

- **STT**: `small.en` Whisper model (auto-downloaded, int8 quantized)
- **TTS**: `kokoro-v1.0.onnx` + `voices-v1.0.bin` (pre-staged from ai-master)
- **Router**: `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (loaded on port 8085)

### Data Flow

1. **Audio Ingestion** → `raphael-stt` (port 8001) transcribes speech to text
2. **Text Query** → `raphael-rag` (port 8002) retrieves relevant context from Qdrant (port 6333)
3. **Intent Routing** → `raphael-router` (port 8085) classifies request and routes to appropriate LLM tier
4. **Response Synthesis** → `raphael-tts` (port 8880) converts text response to audio
5. **Knowledge Sync** → OtterWiki commits trigger `sync_rag` to update Qdrant embeddings

### Recent Enhancements

- **Incremental RAG Sync**: Deleted document paths are now sent during `sync_rag` to keep Qdrant in sync
- **OtterWiki Integration**: Wiki content is automatically synced to Qdrant on every commit
- **Tool Safety Invariant**: Harness policy synced with `MUTATING_TOOLS` for safer execution
- **2-Stage Stall Abort**: Watchdog and ticket system hardened with deduplication and max-seq IDs

## System Integration

The Orin Nano integrates with the broader homelab via:

- **NFS Exports**: NVMe storage accessible to other nodes
- **SSH Access**: Standard SSH port for remote management
- **Tailscale**: VPN connectivity for secure remote access
- **Ansible Automation**: Deployed and configured via `migrate-tier0-to-orin-nano.yml` playbook

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **STT** = Speech-to-Text — Converts audio to written text; enables voice commands for Raphael
- **TTS** = Text-to-Speech — Converts written text to audio; gives Raphael a voice
- **RAG** = Retrieval-Augmented Generation — Enhances LLM responses by retrieving relevant context from a knowledge base before generation
- **Qdrant** — Open-source vector database optimized for similarity search; stores document embeddings for RAG
- **ONNX** = Open Neural Network Exchange — Open format for AI models; enables cross-platform inference
- **DSP** = Digital Signal Processing — Audio manipulation techniques (pitch, emphasis, delay) for voice customization
- **NVMe** = Non-Volatile Memory Express — High-speed storage protocol for PCIe SSDs
- **NFS** = Network File System — Protocol for sharing files over networks
- **LLM**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:03 PM EST.*
