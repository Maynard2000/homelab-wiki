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
- **qdrant** — Vector similarity database; stores embeddings for RAG retrieval on port 6333.
- **raphael-stt** — Speech-to-text sidecar using faster-whisper (`small.en`, int8). FastAPI server at `/opt/raphael-multimodal/stt/server.py` with a homelab vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Qdrant, etc.).
- **raphael-rag** — RAG API server; queries Qdrant and returns context chunks. Root at `/opt/raphael-rag` with local `qdrant_storage` and `cache` directories.
- **raphael-mapper** — Entity/concept mapper service (port 8003).
- **otterwiki** — Lightweight wiki engine (port 8080).
- **raphael-router** — Fast-triage LLM router running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb). Deployed at `/opt/raphael-multimodal/tts/kokoro`.

## Deployment & Wiring

All services are deployed via the Ansible playbook `migrate-tier0-to-orin-nano.yml` targeting `hosts: orin-nano`. Key deployment flow:

1. **System dependencies** — `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` installed via apt.
2. **Directory structure** — `/opt/raphael-multimodal/{stt,tts}`, `/opt/raphael-rag/{qdrant_storage,cache}` created under user `maynard`.
3. **Python venv** — Isolated virtualenv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Kokoro-82M ONNX model and voices bundle copied from ai-master; faster-whisper `small.en` model loaded at runtime.
5. **Systemd units** — Each service registered as a systemd unit, enabled at boot.

### Data Flow

- **Voice pipeline:** Audio → `raphael-stt` (port 8001) → transcribed text → orchestrator → `raphael-tts` (port 8880) → audio response.
- **RAG pipeline:** Query → `raphael-rag` (port 8002) → Qdrant (port 6333) → context chunks → LLM inference on AGX Orin or Z170N.
- **Triage routing:** Incoming requests → `raphael-router` (port 8085, Qwen2.5-3B) → classified and forwarded to appropriate tier.
- **Storage:** NFS export (port 2049) makes NVMe data available to other homelab nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:27 AM EST.*
