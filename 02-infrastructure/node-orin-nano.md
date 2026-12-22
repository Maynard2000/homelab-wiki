# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the [Raphael](/glossary#raphael) pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation ([RAG](/06-learning/how-rag-works)).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM [aarch64](/glossary#aarch64) architecture with an onboard NVIDIA [GPU](/glossary#gpu) accelerator, managed via [systemd](/glossary#systemd) init with [Docker](/glossary#docker) available. It is registered in the homelab inventory and reachable over [SSH](/glossary#ssh) at its configured IP and [FQDN](/glossary#fqdn).

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models — Qwen2.5-3B-Instruct for routing, Whisper-small for STT, Kokoro-82M for TTS — so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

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

The router service on port 8085 runs **Qwen2.5-3B-Instruct-Q4_K_M.gguf**, a quantized 3-billion-parameter model chosen for fast triage on constrained hardware.

### Key Software Stack

The STT sidecar uses **faster-whisper** with the `small.en` model at `int8` precision, served via FastAPI/Uvicorn. It includes a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Tailscale, Proxmox, etc.).

The [TTS](/glossary#tts) sidecar runs **Kokoro-82M** via ONNX Runtime with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the homelab voice profile.

Both sidecars operate inside an isolated Python virtualenv at `/opt/raphael-multimodal/venv`.

## Deployment & Wiring

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/` | STT + TTS root |
| `/opt/raphael-multimodal/stt/` | Whisper server code |
| `/opt/raphael-multimodal/tts/kokoro/` | Kokoro model + voices |
| `/opt/raphael-rag/` | RAG service root |
| `/opt/raphael-rag/qdrant_storage/` | Vector DB data |

### Ansible Playbooks

Two primary playbooks deploy orin-nano services:

- **`migrate-tier0-to-orin-nano.yml`** — Installs system dependencies (ffmpeg, libsndfile1, python3-venv), creates the directory structure, builds the Python venv, installs faster-whisper/kokoro-onnx/onnxruntime, copies the Kokoro-82M ONNX model and voices bundle, writes DSP parameters, and deploys the STT server with the homelab vocabulary prompt.

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on orin-nano (port 8003).

Both playbooks target `hosts: orin-nano` with `become: true` for root privileges.

### Systemd Units

Each service runs as a dedicated systemd unit (`raphael-stt.service`, `raphael-rag.service`, `raphael-tts.service`, `raphael-router.service`, `raphael-mapper.service`, `qdrant.service`, `otterwiki.service`, `nfs-kernel-server.service`). All are enabled at boot and confirmed running with no drift between defined intent and detected state.

### Port Map Summary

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

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM answers by fetching relevant documents from a vector store before generating a response |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can mount them |
| **DSP** | Digital Signal Processing — mathematical adjustments to audio (pitch, reverb, emphasis) |
| **ONNX** | Open Neural Network Exchange — an open format for running ML models across different runtimes |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `orin-nano.home.local`) |
| **aarch64** | 64-bit ARM processor architecture — used by Jetson devices, Raspberry Pi, and Apple Silicon |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Ansible** | An automation tool that uses YAML "playbooks" to configure and deploy software across servers |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state) |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings — the backbone of RAG systems |
| **Quantized (Q4_K_M)** | A model compressed to ~4-bit precision to reduce memory and speed inference, with minimal quality loss |
| **Sidecar** | A lightweight companion service running alongside a main application to handle one specific task |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:05 AM EST.*
