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

### Loaded Models

The Raphael Router on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on the Orin Nano's GPU. This is the only model loaded on this node; all other services are non-LLM sidecars.

### Key Sidecar Details

**STT (Speech-to-Text):** The `raphael-stt` service runs a FastAPI server backed by `faster-whisper` using the `small.en` model at `int8` precision. It exposes a `/v1/audio/transcriptions` endpoint compatible with the OpenAI audio API shape and includes a homelab vocabulary prompt to bias recognition toward domain-specific terms (Raphael, SeaweedFS, Qdrant, Tailscale, etc.).

**TTS (Text-to-Speech):** The `raphael-tts` service uses **Kokoro-82M** via `kokoro-onnx` with ONNX Runtime. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to shape the voice output. The model and voice bundle are pre-staged and copied from the control node during deployment.

**RAG & Qdrant:** The `raphael-rag` service (port 8002) provides the retrieval-augmented generation API. It depends on the local **Qdrant** vector database (port 6333) for embedding storage and similarity search. Storage lives under `/opt/raphael-rag/qdrant_storage`.

**NFS Server:** Port 2049 is served by the kernel NFS server, enabling file-share access to orin-nano's NVMe storage from other homelab nodes.

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks target orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | Raphael AST Repo & Web Contract Mapper |

Both run with `become: true` (root escalation) and target `hosts: orin-nano`.

### Directory Layout

The `migrate-tier0-to-orin-nano.yml` playbook creates the following structure on NVMe:

```
/opt/raphael-multimodal/
  stt/          # Whisper STT server
  tts/kokoro/   # Kokoro-82M ONNX model + voices
  venv/         # Isolated Python virtualenv
/opt/raphael-rag/
  qdrant_storage/
  cache/
```

All directories are owned by user `maynard` with mode `0755`.

### System Dependencies

The playbook installs system packages via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. Python packages are installed into an isolated venv: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.

### Port Summary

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

Per `profile_infra.yaml`, orin-nano reports **drift: none** — all eight defined services are detected as running, and the loaded model on port 8085 matches expectations. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM first retrieves relevant documents from a vector database, then uses them as context to produce a more accurate answer. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share directories over the network so other machines can read/write them as if local. |
| **NVMe** | Non-Volatile Memory Express — a high-speed storage interface for SSDs, much faster than older SATA-based drives. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine-learning models so they can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to alter sound quality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `orin-nano.homelab.local`), including both hostname and domain. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the node matches its declared spec. |
| **Tier-0** | The fastest, lowest-lat

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:56 PM EST.*
