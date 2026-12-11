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
- **qdrant** — Vector similarity database; stores embeddings for semantic search across the homelab's knowledge base.
- **raphael-stt** — Speech-to-text sidecar running faster-whisper (`small.en` model, int8 quantized) via FastAPI/Uvicorn. Accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. Includes a homelab vocabulary prompt to improve recognition of technical terms.
- **raphael-rag** — RAG API server that queries Qdrant for relevant context and assembles augmented prompts for LLM inference.
- **raphael-mapper** — AST (Abstract Syntax Tree) repository and web contract mapper; deployed via `deploy_mapper.yml` Ansible playbook.
- **otterwiki** — Lightweight wiki engine for homelab documentation.
- **raphael-router** — Fast-triage LLM router currently running `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port 8085. Provides quick intent classification before routing to heavier tier-1/tier-2 models.
- **raphael-tts** — Text-to-speech sidecar using Kokoro-82M ONNX model with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) for the Great Sage voice profile.

## Deployment & Wiring

### Directory Structure

All services are deployed under `/opt/` on the NVMe drive:

- `/opt/raphael-multimodal/` — STT and TTS sidecars
  - `/stt/` — faster-whisper server
  - `/tts/kokoro/` — Kokoro ONNX model, voices bundle, and DSP config
  - `/venv/` — Isolated Python virtual environment
- `/opt/raphael-rag/` — RAG API and Qdrant storage
  - `/qdrant_storage/` — Vector database persistence
  - `/cache/` — Embedding and response cache

### Ansible Playbooks

Two primary playbooks manage orin-nano:

1. **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1), creates directory structure, sets up Python venv, installs faster-whisper and kokoro-onnx packages, copies pre-staged Kokoro model files, and writes service configurations.

2. **`deploy_mapper.yml`** — Deploys the AST repository and web contract mapper service.

### Data Flow

1. **Audio Ingestion** → raphael-stt (port 8001) transcribes speech to text
2. **Text Query** → raphael-rag (port 8002) queries qdrant (port 6333) for relevant context
3. **Intent Routing** → raphael-router (port 8085) classifies request and routes to appropriate LLM tier
4. **Response Synthesis** → raphael-tts (port 8880) converts text responses to speech
5. **Knowledge Sync** → OtterWiki content is synced to Qdrant via `sync_rag` on every commit

### Network Configuration

- **Primary Interface**: `enP8p1s0` (Realtek RTL8111/8168) at 1000 Mb/s
- **IP Address**: 192.168.1.116
- **SSH Port**: Standard (22)
- **NFS Export**: Port 2049 for NVMe storage sharing

### Model Loading

The router service has loaded `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (a 3B parameter quantized model) for fast triage decisions. This is a future role transitioning from planned to active.

## Recent Changes

Recent commits show active development:
- **Harness refactoring**: 4-phase state machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE)
- **Watchdog hardening**: 2-stage stall abort, ticket deduplication, secret redaction
- **RAG improvements**: OtterWiki integration in sync_rag, incremental sync with deleted document paths
- **Tool safety**: Synced TOOL SAFETY INVARIANT with harness_policy.MUTATING_TOOLS

## Learning Corner: Acronyms (TLAs) & Key Concepts

**AST** = Abstract Syntax Tree — A tree representation of code structure. The raphael-mapper service uses ASTs to understand code relationships and web contracts.

**DSP** = Digital Signal Processing — Audio manipulation techniques. The TTS service uses DSP parameters (pitch lift, pre-emphasis, reverb taps) to shape the Great Sage voice profile.

**FQDN** = Fully Qualified Domain Name — Complete domain address (e.g., `orin-nano.homelab.local`). Used for service discovery.

**IaC** = Infrastructure as Code — Managing infrastructure through declarative configuration files (Ansible playbooks, YAML profiles) instead of manual setup.

**LLM** = Large Language Model — AI models like Qwen that generate text. The router uses a 3B parameter LLM for fast triage.

**NFS** = Network File System — Protocol for sharing storage over networks. nfs-server exports NVMe storage to other homelab nodes.

**NVMe** = Non-Volatile Memory Express — High-speed storage protocol for SSDs. The 465.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:06 AM EST.*
