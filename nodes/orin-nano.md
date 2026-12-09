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
- **qdrant** — Vector similarity database; stores embeddings for RAG retrieval. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` with the `small.en` model (int8 quantised). Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. A homelab vocabulary prompt primes Whisper for technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX. Model and voices are pre-staged from `ai-master` and copied to `/opt/raphael-multimodal/tts/kokoro`. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce the "Great Sage" voice character.
- **raphael-rag** — FastAPI-based RAG API that queries Qdrant and assembles context windows for downstream LLM inference.
- **raphael-mapper** — Entity/concept mapping service (port 8003) that normalises references across the knowledge graph.
- **otterwiki** — Lightweight Markdown wiki for homelab documentation, served on port 8080.
- **raphael-router** — Currently runs `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (detected on port 8085). This is the active fast-triage model; the node's *future* role is to become the dedicated tier-0 intent classifier.

## Deployment & Wiring

### Ansible Playbook

All Tier-0 services are deployed via `migrate-tier0-to-orin-nano.yml`, which targets `hosts: orin-nano` with `become: true`. Key steps:

1. **System deps** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Directory scaffold** — creates `/opt/raphael-multimodal/{stt,tts}` and `/opt/raphael-rag/{qdrant_storage,cache}` owned by `maynard`.
3. **Python venv** — isolated venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`.
4. **Model staging** — Kokoro-82M ONNX model and voices bundle copied from `ai-master`'s `/tmp/kokoro-stage/`.
5. **Server scripts** — STT and TTS FastAPI servers written in-place with homelab-specific prompts and DSP parameters.

### Data Flow

```
Microphone → raphael-stt (:8001) → transcript
  → raphael-router (:8085, Qwen2.5-3B triage)
  → raphael-rag (:8002) ← qdrant (:6333) embeddings
  → agx-orin llama-server (:8080, Qwen4-35B deep reasoning)
  → raphael-tts (:8880) → speaker
```

The Orin Nano handles the **fast path** (STT, triage, retrieval, TTS) while delegating heavy reasoning to `agx-orin` (`192.168.1.117`). NFS exports on port 2049 allow other nodes to access shared NVMe data without duplicating storage.

### Drift Status

**Drift: none.** All eight defined services are detected running. The only gap is the *future* role (tier-0-fast-triage-router as a dedicated classification-only service), which is not yet separated from the current `raphael-router` instance.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:51 PM EST.*
