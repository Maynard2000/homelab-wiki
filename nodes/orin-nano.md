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
- **raphael-stt** — Speech-to-text sidecar running `faster-whisper` with the `small.en` model (int8 quantised). Exposes a FastAPI endpoint at `/v1/audio/transcriptions` with a homelab-vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Tailscale, etc.).
- **raphael-rag** — RAG API layer that queries Qdrant and assembles context for downstream LLM calls.
- **raphael-mapper** — Entity/concept mapper service; resolves references across documents and knowledge stores.
- **otterwiki** — Lightweight Markdown wiki engine; serves the homelab's living documentation.
- **raphael-router** — Fast intent-classification LLM router. Currently loaded model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb). Model and voices staged from `ai-master` via `/tmp/kokoro-stage/`.

## Deployment & Wiring

### Ansible Playbook

All Tier-0 services are deployed by `migrate-tier0-to-orin-nano.yml`, which targets `hosts: orin-nano` with `become: true`. Key directory layout on NVMe:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
- `/opt/raphael-multimodal/venv/` — Isolated Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn)
- `/opt/raphael-multimodal/tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
- `/opt/raphael-rag/` — RAG API root
- `/opt/raphael-rag/qdrant_storage/` — Qdrant persistence
- `/opt/raphael-rag/cache/` — Embedding/response cache

### Data Flow

1. **Audio in** → `raphael-stt` (port 8001) transcribes via faster-whisper.
2. **Text context** → `raphael-rag` (port 8002) queries Qdrant (port 6333) for relevant embeddings.
3. **Intent routing** → `raphael-router` (port 8085) classifies intent using the 3B Qwen model and dispatches to the appropriate tier (maynard-Z170N-Gaming-5 for fast tactician tasks, agx-orin for deep strategy).
4. **Response out** → `raphael-tts` (port 8880) synthesises speech via Kokoro-82M with custom DSP.
5. **Storage sharing** → `nfs-server` (port 2049) exports NVMe paths so other nodes access Raphael's data stores.

### Drift Status

All eight services show **zero drift** — defined state matches detected running state. The node's `status.defined` field reads `high-speed-router`, reflecting its planned evolution toward a tier-0 triage role alongside its current sensory and RAG duties.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:57 PM EST.*
