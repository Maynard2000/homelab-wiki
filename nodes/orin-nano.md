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
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` with the `small.en` model (int8 quantisation). Accepts audio uploads at `POST /v1/audio/transcriptions` and exposes a `/health` endpoint. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API server that queries Qdrant and returns relevant context chunks for LLM prompt augmentation.
- **raphael-mapper** — Entity/concept mapper service; resolves references across knowledge sources.
- **otterwiki** — Lightweight Markdown wiki engine; serves the homelab's living documentation.
- **raphael-router** — Fast intent-classification LLM currently running **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085. Routes incoming requests to the appropriate downstream tier (tier-1 on z170n, tier-2 on agx-orin).
- **raphael-tts** — Text-to-speech sidecar using **Kokoro-82M** (ONNX format). Serves synthesized audio at port 8880 with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb) tuned for the "Great Sage" voice profile.

## Deployment & Wiring

### Ansible Playbook

All Tier-0 services are deployed via `migrate-tier0-to-orin-nano.yml`, which targets `hosts: orin-nano` with `become: true`. Key steps:

1. **System deps** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Directory scaffold** — creates `/opt/raphael-multimodal/{stt,tts}` and `/opt/raphael-rag/{qdrant_storage,cache}` owned by user `maynard`.
3. **Python venv** — isolated virtualenv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model and voices bundle from ai-master, plus writes `raphael_dsp.json` with fitted DSP parameters.
5. **Service scripts** — writes FastAPI server scripts for STT and TTS, then registers systemd units.

### Data Flow

```
Microphone → raphael-stt (:8001) → text → raphael-router (:8085)
                                              ↓ intent classification
                                    tier-1 (z170n :8080) or tier-2 (agx-orin :8080)
                                              ↓ response text
raphael-rag (:8002) → Qdrant (:6333) → context injection
                                              ↓
raphael-tts (:8880) → Kokoro-82M → audio → speaker
```

### Network & Storage

- **NFS export** on port 2049 allows other homelab nodes to mount the Orin Nano's NVMe for shared dataset access.
- Ethernet at 1 Gb/s on `enP8p1s0` (MAC `48:b0:2d:f7:a3:e6`) provides the primary LAN path.
- Wi-Fi (`wlP1p1s0`, RTL8822CE) is present but currently down — reserved for failover or mobile deployment.

### Drift Status

All eight services show **zero drift**: defined state matches detected running state. The node's status field reads `active` with no discrepancies between operator intent and machine reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:33 PM EST.*
