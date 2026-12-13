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

---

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

The **Raphael Router** on port 8085 runs `Qwen2.5-3B-Instruct-Q4_K_M.gguf`, serving as the fast-triage model that classifies incoming requests before forwarding them to tier-1 or tier-2 nodes.

### Key Models & Directories

| Component | Model / Path |
|---|---|
| STT (Speech-to-Text) | `small.en` (faster-whisper, int8) |
| TTS (Text-to-Speech) | Kokoro-82M ONNX |
| Router LLM | Qwen2.5-3B-Instruct-Q4_K_M |
| Multimodal root | `/opt/raphael-multimodal` |
| RAG root | `/opt/raphael-rag` |
| Qdrant storage | `/opt/raphael-rag/qdrant_storage` |

The STT server includes a **homelab vocabulary prompt** to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.). The TTS sidecar uses a custom DSP profile (`raphael_dsp.json`) with tuned pitch, pre-emphasis, and reverb tap parameters for the "Great Sage" voice character.

---

## Deployment & Wiring

### Ansible Playbooks

Two primary playbooks manage orin-nano:

| Playbook | Purpose |
|---|---|
| `migrate-tier0-to-orin-nano.yml` | Full Tier-0 stack: STT, TTS, RAG, Qdrant |
| `deploy_mapper.yml` | AST Repo & Web Contract Mapper service |

Both target `hosts: orin-nano` with `become: true` (root privileges).

### Deployment Flow (migrate-tier0-to-orin-nano.yml)

1. **System dependencies** — installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag` (with `qdrant_storage/`, `cache/`), owned by user `maynard`.
3. **Python venv** — isolated virtualenv at `/opt/raphael-multimodal/venv`.
4. **Python packages** — installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
5. **Model staging** — copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master.
6. **DSP config** — writes tuned `raphael_dsp.json` with pitch lift, reverb taps, and stereo delay parameters.
7. **Service scripts** — deploys FastAPI server scripts for STT and TTS endpoints.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 2049 | NFS | TCP/UDP |
| 6333 | Qdrant | HTTP |
| 8001 | Raphael STT | HTTP (FastAPI) |
| 8002 | Raphael RAG | HTTP (FastAPI) |
| 8003 | Raphael Mapper | HTTP |
| 8080 | OtterWiki | HTTP |
| 8085 | Raphael Router | HTTP (llama-server) |
| 8880 | Raphael TTS | HTTP (FastAPI) |

### Systemd Units

All eight services run as systemd units with `state: enabled`, ensuring they start on boot. The drift status is **none** — defined intent matches detected reality across all services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **STT** | Speech-to-Text — converting audio (voice input) into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can read/write them as if local. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (pitch, reverb, emphasis) to shape sound quality. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code, used by linters and mappers to understand code structure. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Tier-0** | The fastest, lowest-latency processing tier — handles quick routing and sensory tasks before escalating to heavier compute. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:25 AM EST.*
