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
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantized). Accepts audio uploads via `POST /v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of infrastructure terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
- **raphael-rag** — RAG API layer that queries Qdrant for relevant context and assembles prompts for downstream LLM inference.
- **raphael-mapper** — Context-mapping service that enriches queries with structured metadata before RAG retrieval.
- **otterwiki** — Lightweight wiki engine for homelab documentation.
- **raphael-router** — Fast intent-classification LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (detected loaded model on port 8085). Provides tier-0 triage routing for incoming requests.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb). Serves synthesized audio on port 8880.

## Deployment & Wiring

### Ansible Playbook: `migrate-tier0-to-orin-nano.yml`

All sensory and RAG services are deployed via a single Ansible playbook targeting `hosts: orin-nano` with `become: true`. Key deployment steps:

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal` (STT, TTS, venv) and `/opt/raphael-rag` (qdrant_storage, cache) owned by user `maynard`.
3. **Python venv** — Isolated virtualenv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master to `/opt/raphael-multimodal/tts/kokoro/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted reverb/EQ parameters for the Great Sage voice profile.
6. **Service code** — Deploys FastAPI server scripts for STT and TTS, each wrapped in a systemd unit.

### Data Flow

```
Audio Input → raphael-stt (:8001) → Transcript
                                      ↓
raphael-mapper (:8003) → Context-enriched query
                                      ↓
raphael-rag (:8002) → Queries qdrant (:6333) → Relevant chunks
                                      ↓
raphael-router (:8085) → Intent classification (Qwen2.5-3B)
                                      ↓
Response → raphael-tts (:8880) → Audio Output
```

### Network & Access

- **Primary interface**: `enP8p1s0` at 192.168.1.116, 1000 Mb/s Ethernet.
- **SSH**: Standard port (defined in inventory as `${INVENTORY.orin-nano.ssh_port}`).
- **NFS export**: Port 2049 allows other homelab nodes to mount NVMe storage for shared data access.
- **No drift**: All eight defined services are detected running — zero configuration drift between intent and reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:37 AM EST.*
