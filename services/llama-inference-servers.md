# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Node | Hardware | Role |
|------|----------|------|
| `orin-nano` (`192.168.1.116`) | NVIDIA Jetson Orin Nano | Tier-0 Router |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K + GTX 1080 Ti | Tier-1 Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin (32 GB) | Tier-2 Deep Strategist |

### Service Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B triage) | `orin-nano` (`192.168.1.116`) | `8085` |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | `8080` |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.128`) | `8080` |
| Vision (on-demand) | `agx-orin` (`192.168.1.128`) | `8082` |
| STT (speech-to-text) | `orin-nano` (`192.168.1.116`) | `8001` |
| TTS (text-to-speech) | `orin-nano` (`192.168.1.116`) | `8880` |
| RAG service | `agx-orin` (`192.168.1.128`) | `8002` |
| Mapper | `orin-nano` (`192.168.1.116`) | `8003` |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — which the orchestrator uses to route the full request to the correct backend.

The router uses a **two-pass classification**:

1. **Keyword fast-path** — Hard-coded trigger lists in `router_triage.py` catch obvious cases instantly (e.g., `@router` → CHAT, `@32b`/`@strategist` → STRATEGY, prompts ≥ 601 chars → STRATEGY).
2. **Model inference** — If keywords are ambiguous, the prompt is sent to the 3B model with a strict system prompt and `max_tokens: 6`, `temperature: 0.0` for deterministic classification. A 2.5-second timeout applies; on failure, it falls back to keyword heuristics.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti. Handles **CODE-tier** work: single-file scripts, shell commands, tool lookups, git operations, status checks, and memory/history search. This is the everyday workhorse — fast enough for interactive use, smart enough for code generation.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model, IQ4_XS quantized, split across 2 GGUF shards) on the Jetson AGX Orin's unified memory. Handles **STRATEGY-tier** work: architecture design, multi-file surgery, Ansible playbooks, root-cause diagnosis, and system planning. The 16K context window supports large codebase analysis.

### Supporting Services

- **Vision** (`agx-orin:8082`) — On-demand image analysis endpoint.
- **STT** (`orin-nano:8001`) — Speech-to-text via `/v1/audio/transcriptions`.
- **TTS** (`orin-nano:8880`) — Text-to-speech via `/v1/audio/speech`.
- **RAG** (`agx-orin:8002`) — Retrieval-augmented generation for knowledge lookups.
- **Mapper** (`orin-nano:8003`) — Network topology and node discovery.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-orin-llm.yml` | `agx-orin` | Build llama.cpp, download model, create systemd unit |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Configure GPU inference (llama.cpp + GTX 1080 Ti) |

The `deploy-orin-llm.yml` playbook illustrates the standard pattern:

1. **Swapfile** — Creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom (critical on Jetson where RAM is shared between CPU and GPU).
2. **Build** — Compiles `llama-server` from source via CMake with CUDA support (`cmake --build build --config Release`).
3. **Model download** — Fetches GGUF models from HuggingFace to `/opt/models/` with a 1-hour timeout for large files.
4. **Systemd unit** — Installs `/etc/systemd/system/llama-server.service` for persistent, auto-restarting operation.

### Request Flow

```
User Prompt
    │
    ▼
router_triage.py ──► orin-nano:8085 (3B model)
    │                      │
    │  returns CHAT/CODE/STRATEGY
    │
    ├─ CHAT ──────► orin-nano:8085 (3B answers directly)
    ├─ CODE ──────► maynard-Z170N:8080 (7B coder)
    └─ STRATEGY ──► agx-orin:8080 (35B strategist)
```

### Configuration (`config.py`)

All endpoints are defined as environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:80

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:49 PM EST.*
