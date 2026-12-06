# Homelab Goals & 3-Tier Architecture

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 32B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Tier / Role | Hostname | Hardware | Key Services & Ports |
|:---|:---|:---|:---|
| **Control Plane** | `ai-master` | Intel Core i5-8500T, 16 GB RAM (Lenovo ThinkCentre M720q) | FastAPI/Uvicorn harness (`:8090`), tool registry, Ansible controller, Git workspace |
| **Tier-0: Sensory & Memory Hub** | `orin-nano` | NVIDIA Jetson Orin Nano (16 GB Unified RAM, MAXN, NVMe) | STT `:8001`, TTS `:8880`, RAG `:8002`/`:6333`, Mapper `:8003` |
| **Tier-1: Fast Tactician** | `z170n` | Intel i7-6700K, 16 GB RAM, GTX 1080 Ti (11 GB VRAM, ~484 GB/s) | `Qwen2.5-Coder-14B-Instruct` via `llama-server` (`:8080`, 24,576 ctx, q8_0 KV cache) |
| **Tier-2: Deep Strategist** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB Unified RAM) | `Qwen2.5-32B-Instruct` via `llama-server` (`:8080`, Flash Attention, `--parallel 1`); Vision `Qwen2.5-VL-7B` on-demand (`:8082`) |
| **Edge & Gateway** | `pihole` | Raspberry Pi 4/5 | Pi-hole DNS/DHCP/TFTP/PXE, Caddy reverse proxy, `cloudflared` tunnel |
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | Raspberry Pi 4/5 | Lightweight workers, Docker containers, PXE-booted diskless nodes |

---

## What Each Service Does in Plain English

### Control Plane (`ai-master`)

The brain that never touches a GPU. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all incoming requests—text, voice, or image. It routes work to the appropriate tier, manages tool registries, and serves as the Ansible execution host for the entire cluster. The Git workspace at `/home/maynard/homelab-iac` holds all infrastructure-as-code playbooks.

### Tier-0: Sensory & Memory Hub (`orin-nano`)

This node gives Raphael ears, a voice, and long-term memory:

- **STT (`:8001`)** — `faster-whisper` running the `small.en` model with a custom homelab vocabulary prompt. Converts voice audio to text.
- **TTS (`:8880`)** — `Kokoro-82M` with a fitted "Great Sage" crystalline stereo DSP pipeline. Converts text responses back to speech.
- **RAG (`:8002` / `:6333`)** — `FastEmbed` using `BAAI/bge-small-en-v1.5` for embeddings, backed by a **Qdrant** vector database on NVMe. Provides semantic search over documentation, code, and notes.
- **Mapper (`:8003`)** — Spatial topology mapping service.

### Tier-1: Fast Tactician (`z170n`)

A dedicated discrete-GPU inference node. Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default path for everyday queries.

### Tier-2: Deep Strategist (`agx-orin`)

Handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. Runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket activation pattern—spinning up only when image analysis is requested.

### Edge & Gateway (`pihole` + Workers)

- **Pi-hole** provides DNS filtering, DHCP, and TFTP/PXE boot services for diskless worker nodes.
- **Caddy** acts as the reverse proxy, routing external requests to internal services.
- **`cloudflared`** establishes an HTTP/2 tunnel for secure remote access.
- **Tailscale Serve** provides HTTPS gateway access for trusted mobile PWA and microphone access.

---

## How It Is Deployed & Wired Together

### Request Routing & Escalation Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice audio** is forwarded asynchronously to `orin-nano:8001` (`faster-whisper`) for transcription.
3. **Tier selection** (`_get_active_llm`): Tier-1 (`z170n` 14B) is the default for fast tool-calling loops. Complex planning escalates to Tier-2 (`agx-orin` 32B).
4. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with relevant documentation.
5. **Responses** are routed back through the control plane; optional TTS synthesis via `orin-nano:8880`.

### Configuration & Environment Variables

All service endpoints are defined in `config.py` as environment variables with sensible defaults:

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep reasoning |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Spatial topology |

### Infrastructure-as-Code Deployment

All worker node deployments are performed exclusively through **Ansible playbooks** in `~/homelab-iac`, verified with `--check --diff` before apply. Key locked directives from `profile_user.yaml`:

- **DIR-003**: Worker Pis boot via PXE from `pihole-pi` with no SD cards required.
- **DIR-004**: The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2.
- **DIR-006**: IP addresses and ports are referenced as inventory variables, never hardcoded literals.
- **DIR-007**: Deployments are exclusively through Ansible playbooks, verified with `--check --diff`.

### Storage Architecture

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001).
- **Bulk media and objects** (photos, videos, drive files, cluster artifacts) are stored on the **SeaweedFS** S3/Filer endpoint (DIR-002).

### Active Projects

| Project | Status | Description |
|:---|:---|:---|
| **Homelab AI Cluster** | In Progress | Tiered inference topology across `ai-master`, `z170n`, and `agx-orin` |
| **SeaweedFS NAS** | Planned | Master/Filer/Volume/S3 on a 10G SFP+ node; diskless workers as volume nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:11 UTC.*
