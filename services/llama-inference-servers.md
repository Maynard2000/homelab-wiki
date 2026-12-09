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

The router uses a **two-pass classification** strategy:

1. **Keyword fast-path** — Before ever calling the model, `router_triage.py` checks for explicit `@`-mentions (`@router`, `@14b`, `@32b`), trigger words (`architect`, `refactor`, `deploy`), and prompt length (≥601 chars → STRATEGY). This avoids a network round-trip for obvious cases.
2. **Model inference** — If keywords are ambiguous, the prompt (truncated to 500 chars) is sent to the 3B model with `max_tokens: 6` and `temperature: 0.0` for deterministic single-word output. Timeout is 2.5 seconds; on failure it falls back to keyword matching.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti (11 GB VRAM). This tier handles **CODE** requests: single-file scripts, shell commands, tool lookups, git operations, and status checks. It's the workhorse for day-to-day automation tasks — fast enough for interactive use, smart enough for code generation.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model, IQ4_XS quantized) on the Jetson AGX Orin's 32 GB unified memory. This tier handles **STRATEGY** requests: architecture design, multi-file refactoring, Ansible playbook authoring, root-cause diagnosis, and system planning. The model is split across two GGUF shards (`00001-of-00002`).

The playbook (`deploy-orin-llm.yml`) provisions a **16 GB NVMe swapfile** at `/swapfile` to give the unified memory architecture headroom when loading large models.

---

## 3. How It's Deployed & Wired Together

### Deployment Pipeline

Each tier is deployed via a dedicated Ansible playbook:

- **`z170n.yml`** — Configures the Z170N node: compiles llama.cpp from source with CUDA support, downloads the 7B model, and creates a `llama-server.service` systemd unit.
- **`deploy-orin-llm.yml`** — Targets `agx-orin`: creates the 16 GB swapfile, compiles llama-server from `/opt/llama.cpp`, downloads models to `/opt/models/`, and installs the systemd unit at `/etc/systemd/system/llama-server.service`.

Key deployment details:
- Models are stored in `/opt/models/` (owned by `maynard:maynard`, mode `0755`)
- Compilation uses `cmake --build` with `-j {{ ansible_processor_vcpus }}` for full core utilization
- The systemd service is enabled and auto-starts on boot
- Context size is set to **16,384 tokens** on the AGX Orin

### Request Flow

```
User Prompt
    │
    ▼
router_triage.py ──► classify_tier()
    │
    ├─ CHAT ──────► orin-nano:8085 (3B, direct answer)
    ├─ CODE ──────► maynard-Z170N:8080 (7B coder)
    └─ STRATEGY ──► agx-orin:8080 (35B MoE)
```

The orchestrator reads all endpoint URLs from `config.py`, which loads from environment variables (`.env` file) with sensible defaults. Each URL follows the pattern `http://<host>:<port>/v1`, pointing to the standard OpenAI-compatible API.

### Recent Architecture Additions

Per commit `350d283`, the orchestrator now implements a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate. This means the system maintains separate key-value cache zones for different context windows, preventing cache pollution between tiers and enabling efficient context switching when the router escalates between CHAT → CODE → STRATEGY within a single session.

The harness (commit `44e802c`) caps consecutive tool parse/lint errors at **2 retries**, preventing runaway loops when a model produces malformed tool calls.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:37 AM EST.*
