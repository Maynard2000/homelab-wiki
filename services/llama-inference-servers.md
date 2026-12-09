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

The router uses a **two-phase classification** strategy:

1. **Keyword/regex fast-path** — checks for explicit `@router`, `@14b`, `@32b`, `@strategist` tags, prompt length (≥601 chars → STRATEGY), and curated trigger-word lists for strategy and tool-use patterns.
2. **LLM fallback** — if keywords are ambiguous, it sends the first 500 characters to the 3B model with a strict system prompt and `max_tokens: 6`, `temperature: 0.0`. A 2.5-second timeout ensures it never blocks the pipeline.

This means the 3B model is only invoked when cheap heuristics can't decide — keeping latency near zero for most requests.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs **`qwen2.5-coder-7b`** on a GTX 1080 Ti (11 GB VRAM). This tier handles `CODE`-classified prompts: single-file scripts, shell commands, tool lookups, git operations, status checks, and file/memory searches. It's the workhorse for day-to-day operational tasks — fast enough for interactive use, smart enough for code generation.

Deployed via the `z170n.yml` Ansible playbook, which compiles llama.cpp with CUDA support and configures a `llama-server.service` systemd unit.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heavyweight tier. Currently running **`Qwen4-35B-A3B-UD-IQ4_XS`** (a 35B-parameter Mixture-of-Experts model with ~3B active parameters per token, quantized to IQ4_XS). This handles `STRATEGY`-classified prompts: architecture design, multi-file refactoring, Ansible playbook authoring, root-cause diagnosis, and system planning.

The `deploy-orin-llm.yml` playbook provisions this node with:
- A **16 GB NVMe swapfile** at `/swapfile` for unified memory headroom (critical for large models on Jetson's shared memory architecture)
- Models stored in `/opt/models/`
- llama.cpp compiled from source at `/opt/llama.cpp`
- Context size of **16,384 tokens**
- A `llama-server.service` systemd unit (enabled, running)

> **Note:** The original playbook targeted `Qwen2.5-32B-Instruct-Q4_K_M.gguf` (~19.8 GB). The currently loaded model has been updated to `Qwen4-35B-A3B-UD-IQ4_XS` (split across two shards), reflecting an upgrade to a newer, more capable architecture.

---

## 3. How It's Deployed & Wired Together

### Deployment Pipeline

Each tier is provisioned by a dedicated Ansible playbook:

- **`z170n.yml`** → Tier-1 on `maynard-Z170N-Gaming-5` (x86_64, CUDA)
- **`deploy-orin-llm.yml`** → Tier-2 on `agx-orin` (aarch64, CUDA)

Both playbooks follow the same pattern:
1. Clone/compile llama.cpp with CUDA (`cmake --build build --target llama-server`)
2. Download the GGUF model to `/opt/models/`
3. Write `/etc/systemd/system/llama-server.service`
4. Enable and start the service

### Request Flow

```
User Prompt
    │
    ▼
router_triage.py ──► classify_tier(prompt)
    │                      │
    │  keyword fast-path   │  LLM fallback (3B on orin-nano:8085)
    │                      │
    ├── CHAT ──────────────┼──► (handled locally or Tier-0)
    ├── CODE ──────────────┼──► maynard-Z170N-Gaming-5:8080
    └── STRATEGY ──────────┼──► agx-orin:8080
```

The orchestrator reads endpoint URLs from `config.py`, which resolves them from environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:43 PM EST.*
