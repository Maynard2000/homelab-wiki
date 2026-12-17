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

| Port | Model |
|---|---|
| 8085 | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Key Software Dependencies

Deployed via the `migrate-tier0-to-orin-nano.yml` playbook, the node uses an isolated Python venv at `/opt/raphael-multimodal/venv` containing:

- **faster-whisper** — optimized Whisper inference (model: `small.en`, int8 quantization)
- **kokoro-onnx** + **onnxruntime** — lightweight TTS engine
- **FastAPI** + **Uvicorn** — async HTTP serving for all sidecar APIs
- **ffmpeg**, **libsndfile1** — audio processing backends

Directory layout on NVMe:

```
/opt/raphael-multimodal/
├── stt/server.py
├── tts/kokoro/
│   ├── kokoro-v1.0.onnx
│   ├── voices-v1.0.bin
│   └── raphael_dsp.json
└── venv/

/opt/raphael-rag/
├── qdrant_storage/
└── cache/
```

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 deploy: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper service |

Both playbooks target `hosts: orin-nano` with `become: true` (root privileges).

### Port Map

| Port | Protocol | Function |
|---|---|---|
| 2049 | NFS | File sharing to other nodes |
| 6333 | HTTP | Qdrant vector DB API |
| 8001 | HTTP | STT transcription endpoint |
| 8002 | HTTP | RAG API endpoint |
| 8003 | HTTP | Mapper service |
| 8080 | HTTP | OtterWiki web UI |
| 8085 | HTTP | Router (llama-server, Qwen2.5-3B) |
| 8880 | HTTP | TTS synthesis endpoint |

### Systemd Units

Each service runs as a dedicated systemd unit (`.service`), ensuring automatic restart on failure and boot-time activation. All eight units are in `enabled` state and confirmed `running` by discovery — drift is **none**.

### STT Endpoint Detail

The STT sidecar exposes:

- `GET /health` — returns node identity and model name
- `POST /v1/audio/transcriptions` — accepts audio file upload, returns transcription using `small.en` Whisper model with a homelab vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.)

### TTS DSP Parameters

The Kokoro TTS engine is tuned via `raphael_dsp.json` with fitted parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap reverb (8.0/15.5/24.0 ms), and stereo width 6.8 ms — optimized for natural-sounding speech output on the edge device.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used by the Mapper service |
| **DSP** | Digital Signal Processing — audio manipulation (pitch, reverb, emphasis) applied to TTS output |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix for network addressing |
| **GGUF** | GPT-Generated Unified Format — quantized model file format used by llama.cpp for efficient local inference |
| **NFS** | Network File System — protocol allowing remote file access over the network (port 2049) |
| **ONNX** | Open Neural Network Exchange — open format for ML models enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — technique combining LLM output with retrieved documents from a vector DB |
| **STT** | Speech-to-Text — transcription of audio into written text (Whisper model) |
| **TTS** | Text-to-Speech — synthesis of spoken audio from written text (Kokoro model) |
| **Tier-0** | The fastest, lowest-latency processing layer — handles routing and sensory I/O before heavier tiers engage |
| **Uvicorn** | ASGI HTTP server for Python — serves FastAPI applications asynchronously |
| **Vector DB** | Database optimized for storing and querying high-dimensional embeddings (Qdrant here) |
| **Venv** | Python virtual environment — isolated dependency space preventing package conflicts |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state in IaC |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:22 PM EST.*
