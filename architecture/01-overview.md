# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node (`hostname` / `IP`) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B v1.1 | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B v1.5 | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B v1.5 | 7.6 GB | Utility / Appliance |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B v1.1 | 3.7 GB | General Worker |

---

## Service & Port Map

### `agx-orin` (`192.168.1.128`) — Tier-2 Deep Strategist

- **llama-server** — port `8080`, unit `llama-server.service`. Runs `Qwen4-35B-A3B-UD-IQ4_XS` (35B MoE reasoning model). Handles complex multi-file code surgery and architectural planning.
- **raphael-rag** — port `8002`, unit `raphael-rag.service`. Semantic RAG search endpoint for document retrieval and knowledge grounding.
- **qdrant** — port `6333`, unit `qdrant.service`. Vector database backing the RAG pipeline.

### `maynard-Z170N-Gaming-5` (`192.168.1.103`) — Tier-1 Fast Tactician

- **llama-server** — port `8080`. Runs `qwen2.5-coder-7b` on the GTX 1080 Ti's discrete VRAM. Delivers high-token-rate responses for everyday queries and tool loops.

### `orin-nano` (`192.168.1.116`) — Tier-0 Sensory & Memory

- **Router** — port `8085`. Lightweight routing layer (`ROUTER_URL`) that dispatches requests to the appropriate inference tier.
- **STT** — port `8001`. Voice transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** — port `8880`. Speech synthesis endpoint (`/v1/audio/speech`).
- **Mapper** — port `8003`. Network/service discovery mapper.
- **Model** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for lightweight local tasks.

### `ai-master` (`192.168.1.102`) — Control Plane

- Runs the Raphael orchestrator (Python/FastAPI). No heavy model weights or vector DBs.
- Default local LLM endpoint: `127.0.0.1:8080` (configurable via `LLM_HOST`/`LLM_PORT`).
- PXE HTTP service on port `8081` for network boot provisioning.

---

## How It's Wired Together

### Configuration Flow

`config.py` is the single source of truth for all endpoint URLs. It reads from `.env` and falls back to hardcoded defaults. Key data flows:

1. **User query** arrives at `ai-master`'s FastAPI orchestrator.
2. The **router** on `orin-nano:8085` classifies complexity and routes to the right tier.
3. Simple queries → `maynard-Z170N-Gaming-5:8080` (fast 7B coder).
4. Complex planning → `agx-orin:8080` (35B reasoning model).
5. RAG-augmented queries hit `agx-orin:8002` → Qdrant `6333` for vector search.
6. Voice input → `orin-nano:8001` (STT) → orchestrator → TTS `orin-nano:8880` for spoken output.

### Deployment & IaC

All worker services are managed via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file defines each node's roles, services, and expected state using a three-state model:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

Each node's `status.drift` field reports `none` when defined and detected states match. Services run as **systemd units** (or openrc on Alpine-based Pi nodes), and `inventory.json` is the live discovery snapshot updated via periodic probing.

### Recent Changes

Recent commits tightened context-window handling (`n_ctx=active_ctx_limit` passed to telemetry parsing), clamped `max_tokens` dynamically for 8K context, gated multi-hop loops to spool tools, and added cross-repo zero-match fallback to `grep_repo`. Model identifiers in `config.py` now explicitly track each node's loaded GGUF path for accurate routing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:29 PM EST.*
