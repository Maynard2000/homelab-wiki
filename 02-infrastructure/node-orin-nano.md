# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation (RAG).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA GPU accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over SSH at its configured IP and FQDN.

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast inference on the Orin Nano's GPU. This model handles tier-0 fast triage — classifying incoming requests and routing them to the appropriate tier-1 or tier-2 compute node.

### Key Models & Dependencies

| Component | Model / Package |
|---|---|
| STT sidecar | faster-whisper `small.en` (int8) |
| TTS sidecar | Kokoro-82M ONNX |
| Router LLM | Qwen2.5-3B-Instruct-Q4_K_M |
| Vector DB | Qdrant |

The STT server exposes a `/v1/audio/transcriptions` endpoint compatible with the OpenAI audio API shape, pre-loaded with a homelab vocabulary prompt to improve recognition of domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). The TTS sidecar uses a custom DSP parameter set (`raphael_dsp.json`) with tuned pitch, pre-emphasis, and stereo width for the "Great Sage" voice profile.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: creates the directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up an isolated Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro-82M ONNX model and voice bundle from ai-master, and writes the STT/TTS server scripts.
- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service (port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for root-level system changes.

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT & TTS sidecar root |
| `/opt/raphael-multimodal/stt/` | Whisper STT server |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro TTS model + DSP |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/raphael-rag/` | RAG API root |
| `/opt/raphael-rag/qdrant_storage/` | Qdrant data |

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

All services are managed as systemd units with `state: enabled`, ensuring they start on boot. The drift status is **none** — every defined service is detected and running, confirming clean alignment between declared intent and observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, emphasis, stereo width) to shape voice output. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `orin-nano.home.local`). |
| **GGUF** | A quantized model file format optimized for llama.cpp inference, encoding weights and metadata in a single file. |
| **NFS** | Network File System — a protocol allowing remote machines to mount and access files over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses by fetching relevant context from a vector database before generating an answer. |
| **SSH** | Secure Shell — encrypted remote terminal access, the primary management channel for headless nodes. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled here by faster-whisper). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (handled here by Kokoro-82M). |
| **Tier-0** | The fastest, lowest-latency inference tier — used for quick triage and routing decisions before escalating to heavier compute. |
| **Venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings — Qdrant is the implementation used here. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:21 PM EST.*
