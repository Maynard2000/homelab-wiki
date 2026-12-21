# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models (Qwen2.5-3B for routing, Whisper-small for STT, Kokoro-82M for TTS) so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson Orin Nano |
| Architecture | aarch64 |
| Accelerator | NVIDIA GPU (onboard) |
| OS / Init | Linux / systemd |
| Docker | Available |

### Service Inventory

All services are defined, enabled, and confirmed running with **zero drift**:

| Service | Port | Unit |
|---|---|---|
| NFS Server | 2049 | `nfs-kernel-server.service` |
| Qdrant (vector DB) | 6333 | `qdrant.service` |
| Raphael STT | 8001 | `raphael-stt.service` |
| Raphael RAG | 8002 | `raphael-rag.service` |
| Raphael Mapper | 8003 | `raphael-mapper.service` |
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

The router service loads **Qwen2.5-3B-Instruct-Q4_K_M.gguf** on port 8085, providing fast local triage before requests are forwarded to tier-1 or tier-2 nodes.

### Key Models & Directories

| Component | Model / Path |
|---|---|
| STT (speech-to-text) | Whisper `small.en` (int8) |
| TTS (text-to-speech) | Kokoro-82M ONNX |
| Router LLM | Qwen2.5-3B-Instruct Q4_K_M |
| Multimodal root | `/opt/raphael-multimodal` |
| RAG root | `/opt/raphael-rag` |
| Kokoro models | `/opt/raphael-multimodal/tts/kokoro` |

The STT server includes a **homelab vocabulary prompt** to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). The TTS pipeline applies custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap delay tuning for a polished voice output.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper |

The **migrate-tier0** playbook performs these key steps:

1. **System dependencies** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag` (with `qdrant_storage/`, `cache/`), all owned by user `maynard`.
3. **Python venv** — isolated virtualenv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master.
5. **DSP config** — writes fitted `raphael_dsp.json` with pitch lift (1.08), pre-emphasis (0.085), and three-tap delay profile.
6. **Service scripts** — deploys FastAPI servers for STT (port 8001) and TTS (port 8880), each with `/health` endpoints.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### Drift Status

Per `profile_infra.yaml`, orin-nano reports **drift: none** — all defined services are detected and running. The future role `tier-0-fast-triage-router` is planned but excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (e.g., Kokoro-82M). |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can read/write them. |
| **ONNX** | Open Neural Network Exchange — an open format for storing trained ML models that runs across different hardware and runtimes. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, delay, emphasis) to improve quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **aarch64** | 64-bit ARM processor architecture — used by Jetson devices, Raspberry Pi, and Apple Silicon. |
| **GPU** | Graphics Processing Unit — a chip optimized for parallel math, used here for AI inference acceleration. |
| **systemd** | The init system and service manager on most modern Linux distributions — starts, stops, and monitors daemons. |
| **Drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state). Zero drift = perfect alignment. |
| **Tier-0** | The fastest, lowest-latency layer in the Raphael pipeline — handles quick triage and sensory I

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:03 AM EST.*
