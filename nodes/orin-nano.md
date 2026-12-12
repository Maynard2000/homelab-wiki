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
- **qdrant** — Vector database storing embeddings for the RAG pipeline. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` (model: `small.en`, int8 quantized) via FastAPI/Uvicorn. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms.
- **raphael-rag** — RAG API server at `/opt/raphael-rag`. Queries Qdrant for relevant context and feeds retrieved chunks to downstream LLM tiers.
- **raphael-mapper** — Graph-augmented code mapper service (port 8003).
- **otterwiki** — Wiki application for homelab documentation (port 8080).
- **raphael-router** — Tier-0 fast triage router running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (detected loaded model on port 8085). Performs lightweight intent classification before dispatching to heavier tiers.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap delay). Serves synthesized audio at port 8880.

## Deployment & Wiring

### Directory Layout (NVMe)

All services are rooted under `/opt` on the 465 GB NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, onnxruntime, soundfile, numpy)
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector data
  - `cache/` — Embedding and retrieval cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook deploys the full sensory and RAG stack:

1. **System deps** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory creation** — Creates the `/opt/raphael-multimodal` and `/opt/raphael-rag` trees owned by user `maynard`.
3. **Python venv** — Creates isolated virtualenv at `/opt/raphael-multimodal/venv`.
4. **Pip packages** — Installs `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
5. **Model staging** — Copies pre-staged `kokoro-v1.0.onnx` and `voices-v1.0.bin` from ai-master.
6. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted parameters (pitch_lift: 1.08, pre_emphasis: 0.085, multi-tap delay with gains, stereo width 6.8 ms, MSE loss 0.201).
7. **STT server** — Deploys `server.py` with homelab vocabulary prompt for Whisper.

### Data Flow

```
Audio Input → raphael-stt (:8001) → Transcript
                                      ↓
                              raphael-router (:8085)
                              [Qwen2.5-3B triage]
                                      ↓
                              raphael-rag (:8002)
                              [queries Qdrant :6333]
                                      ↓
                              Tier-1/Tier-2 LLM nodes
                                      ↓
                              raphael-tts (:8880) → Audio Output
```

### Recent Changes (Git)

- **sync_rag enhancements** — OtterWiki now included in `sync_rag`; deleted document paths sent during incremental sync; Qdrant synced on every commit.
- **Harness refactor** — 4-phase state machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) extracted.
- **Watchdog hardening** — 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction.
- **Tool safety** — TOOL SAFETY INVARIANT synced with `harness_policy.MUTATING_TOOLS`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|----------|-----------|---------------------|
| **SoC** | System on Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — enables compact edge AI |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the 465 GB NVMe holds all model weights and vector data |
| **NFS** | Network File System | Allows other homelab nodes to mount orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:09 PM EST.*
