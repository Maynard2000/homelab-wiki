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

- **nfs-server** — Exports NVMe storage over NFS so other nodes can mount Raphael's data directories.
- **qdrant** — Vector similarity database; stores document embeddings for semantic search. Data lives at `/opt/raphael-rag/qdrant_storage`.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantization). Accepts audio uploads at `/v1/audio/transcriptions` and returns transcripts. Includes a homelab vocabulary prompt to improve recognition of technical terms (Raphael, SeaweedFS, Qdrant, etc.).
- **raphael-rag** — RAG API server that queries Qdrant for relevant document chunks and assembles context for LLM prompts. Deployed via `migrate-tier0-to-orin-nano.yml` playbook.
- **raphael-mapper** — AST Repo & Web Contract Mapper; deployed via `deploy_mapper.yml` playbook. Parses code repositories and web contracts into structured representations.
- **otterwiki** — Lightweight wiki engine serving as the human-readable knowledge base. Recent commits show it is now included in `sync_rag` and synced to Qdrant on every commit.
- **raphael-router** — Fast triage LLM running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085. Performs lightweight intent classification before routing requests to heavier tier-1 or tier-2 models.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb). Serves synthesized audio on port 8880.

## Deployment & Wiring

### Directory Layout

All services are rooted under `/opt/` on the NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `stt/server.py` — faster-whisper FastAPI app
  - `tts/kokoro/` — Kokoro-82M ONNX model, voices bundle, and `raphael_dsp.json`
  - `venv/` — Isolated Python virtualenv with all dependencies
- `/opt/raphael-rag/` — RAG stack
  - `qdrant_storage/` — Qdrant vector data
  - `cache/` — Embedding and retrieval cache

### Ansible Playbooks

Two primary playbooks provision this node:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system audio dependencies (ffmpeg, libsndfile1), creates the directory structure, builds the Python venv, installs faster-whisper + kokoro-onnx + FastAPI, copies pre-staged Kokoro model files from ai-master, writes DSP parameters, and deploys the STT server script.
2. **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to orin-nano.

### Data Flow

```
Microphone → raphael-stt (:8001) → transcript → raphael-router (:8085)
                                                      ↓
                                              intent classification
                                                      ↓
                              tier-1 (maynard) or tier-2 (agx-orin) LLM
                                                      ↓
                                              response text
                                                      ↓
                              raphael-tts (:8880) → speaker output

Document commit → otterwiki (:8080) → sync_rag → qdrant (:6333)
                                                      ↑
                              raphael-rag (:8002) ← semantic query
```

### Recent Changes (from Git)

- **sync_rag now includes OtterWiki** — Every wiki commit triggers an incremental sync to Qdrant, keeping the vector store fresh.
- **Deleted document paths sent during sync** — Ensures stale embeddings are pruned from Qdrant when documents are removed.
- **4-phase state machine refactor** — The harness now uses PLAN→VALIDATE→EXECUTE→UPDATE_STATE phases for safer tool execution.
- **2-stage stall abort + ticket dedup** — Watchdog improvements prevent hung operations and duplicate tickets.

## Drift Status

**None.** All eight defined services are detected as running. The `raphael-router` is confirmed loaded with `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085. The node's defined and detected states are fully aligned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Full Name | Why It Matters Here |
|-----|-----------|---------------------|
| **SoC** | System on a Chip | The Orin NX integrates CPU, GPU, and memory controller on one chip — key to the board's compact edge-AI form factor |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the 465 GB NVMe drive holds all model weights and vector data |
| **NFS** | Network File System | Protocol for sharing storage over the network; lets other nodes access orin-nano's data |
| **STT** | Speech-to-Text | Converts spoken audio into text; powered by faster-whisper on this node |
| **TTS** | Text-to-Speech | Converts text back to audio; powered by Kokoro-82M ONNX on this node |
| **RAG** | Retrieval-Augmented Generation | Technique that retrieves relevant documents before generating a response; or

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:51 AM EST.*
