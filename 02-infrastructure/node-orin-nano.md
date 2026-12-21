# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with Docker available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, the lightweight model used for fast intent classification and request triage before forwarding to tier-1 or tier-2 nodes.

### Key Models & Directories

| Component | Model / Path |
|---|---|
| STT (speech-to-text) | `small.en` (faster-whisper, int8) |
| TTS (text-to-speech) | Kokoro-82M ONNX |
| Router LLM | Qwen2.5-3B-Instruct-Q4_K_M |
| Multimodal root | `/opt/raphael-multimodal` |
| RAG root | `/opt/raphael-rag` |
| Qdrant storage | `/opt/raphael-rag/qdrant_storage` |

The [STT](/glossary#stt) server includes a **homelab vocabulary prompt** to bias transcription toward domain-specific terms (Raphael, [SeaweedFS](/glossary#seaweedfs), [Tailscale](/glossary#tailscale), Proxmox, etc.), reducing misrecognition of infrastructure jargon.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

- **`migrate-tier0-to-orin-nano.yml`** — Deploys the full Tier-0 sensory stack: installs system dependencies (ffmpeg, libsndfile1), creates the directory structure under `/opt/raphael-multimodal`, sets up an isolated Python venv, installs faster-whisper and kokoro-onnx, copies the Kokoro-82M ONNX model and voices bundle, writes DSP parameters (`raphael_dsp.json`), and deploys the STT and TTS FastAPI servers.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper service on orin-nano.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS Server | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP |
| 8002 | Raphael RAG | HTTP |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP |
| 8880 | Raphael TTS | HTTP |

### Systemd Units

Each service runs as a dedicated systemd unit (e.g., `raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`). All units are set to `enabled` state, ensuring they start on boot. The drift status is **none** — defined intent matches detected reality across all eight services.

### Directory Layout

```
/opt/raphael-multimodal/
├── stt/          # faster-whisper server
├── tts/
│   └── kokoro/   # Kokoro-82M ONNX + voices + DSP
├── venv/         # Isolated Python environment
/opt/raphael-rag/
├── qdrant_storage/
├── cache/
```

All directories are owned by user `maynard` with mode `0755`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio signals (pitch, emphasis, reverb). |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator optimized for parallel computation, used here for AI inference. |
| **Init** | Initialization system — the first process started at boot; here, systemd manages all services. |
| **NFS** | Network File System — a protocol allowing remote file access over the network (port 2049). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that grounds LLM responses in external knowledge by retrieving relevant documents from a vector database before generation. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **STT** | Speech-to-Text — the process of converting spoken audio into written text (here, via faster-whisper). |
| **TTS** | Text-to-Speech — the process of synthesizing human-like audio from written text (here, via Kokoro-82M). |
| **Venv** | Virtual Environment — an isolated Python directory preventing dependency conflicts between projects. |
| **Tier-0** | The fastest, lowest-latency processing layer — handles quick triage and sensory I/O before escalating to heavier compute tiers. |
| **Drift** | The difference between defined (intended) configuration and detected (actual) state; zero drift means perfect alignment. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:04 PM EST.*
