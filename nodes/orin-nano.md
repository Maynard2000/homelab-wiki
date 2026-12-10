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
- **qdrant** — Vector similarity database; stores embeddings for retrieval-augmented generation. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` with the `small.en` model (int8 quantised). Accepts audio via `POST /v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server that queries Qdrant and assembles context windows for LLM inference.
- **raphael-mapper** — Entity/concept mapper service for knowledge-graph linking.
- **otterwiki** — Lightweight wiki engine serving the homelab's documentation at port 8080.
- **raphael-router** — Fast intent-classification LLM router currently running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085. This is the only LLM loaded on this node.
- **raphael-tts** — Text-to-speech sidecar using **Kokoro-82M** (ONNX format). Serves synthesised audio on port 8880 with custom DSP parameters (`raphael_dsp.json`) tuned for pitch lift, pre-emphasis, and stereo width.

## Deployment & Wiring

### Directory Layout

All services are deployed under two root directories on the NVMe drive:

- `/opt/raphael-multimodal/` — STT, TTS, and shared Python venv
- `/opt/raphael-rag/` — Qdrant storage, RAG API, and cache

### Ansible Playbook

The `migrate-tier0-to-orin-nano.yml` playbook handles full provisioning:

1. **System deps** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`
2. **Directory creation** — creates the multimodal and RAG directory trees owned by `maynard`
3. **Python venv** — isolated venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model and voice bundle from `ai-master`
5. **DSP config** — writes mathematically fitted DSP parameters (pitch lift 1.08, MSE loss 0.201)
6. **Service scripts** — deploys FastAPI server scripts for STT and TTS

### Data Flow

```
Audio Input → raphael-stt (:8001) → transcript
                                      ↓
                              raphael-rag (:8002) ←→ qdrant (:6333)
                                      ↓
                              context window → LLM tier (remote)
                                      ↓
                              raphael-tts (:8880) → audio output
```

The router (`:8085`) sits upstream, classifying intent before routing to the appropriate LLM tier. NFS (`:2049`) exposes NVMe storage to other homelab nodes for shared access to embeddings and model artifacts.

### Drift Status

**No drift detected.** All eight defined services are confirmed running with matching ports. The router's loaded model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) matches the detected state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:58 AM EST.*
