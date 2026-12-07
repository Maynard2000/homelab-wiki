# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Tier | Host | Hardware | Model | Port | Role |
|------|------|----------|-------|------|------|
| **Tier-0 (Router)** | `orin-nano` | NVIDIA Jetson Orin Nano | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | `8085` | Fast triage / classification |
| **Tier-1 (Fast Tactician)** | `maynard-Z170N-Gaming-5` | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) | `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` | `8080` | Coding, tool-calling, log compression |
| **Tier-2 (Deep Strategist)** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB unified RAM) | `Qwen2.5-32B-Instruct-Q4_K_M.gguf` (profile shows `Qwen4-35B-A3B` loaded) | `8080` | Architecture, root-cause diagnosis, multi-file surgery |
| **Vision (on-demand)** | `agx-orin` | Same as Tier-2 | `Qwen2.5-VL-7B` | `8082` | Image/vision tasks via systemd socket activation |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — in under 2.5 seconds. This keeps expensive models free for work that actually needs them.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A 14B coding-specialist model running on a dedicated GPU. It handles single-file scripts, shell commands, syntax fixes, git operations, and any task tagged as `CODE` by the router. The 1080 Ti's 11 GB VRAM comfortably fits the Q4_K_M quantization (~9 GB). Configured with 24,576-token context and `q8_0` KV cache quantization.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to reside in shared RAM rather than dedicated VRAM. A 16 GB NVMe swapfile is provisioned for headroom.

### Vision Endpoint (`agx-orin:8082`)

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket activation. It only spins up when a request arrives on port 8082, keeping the GPU/RAM free otherwise. Used for image analysis and vision tasks.

---

## 3. How It Is Deployed & Wired Together

### A. Deployment via Ansible

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace, starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`, notifies `Restart llama-server` handler |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B inference on port `8080` with 24,576 context |

All playbooks run with `become: true` (root privileges) and target the `maynard` user for file ownership.

### B. Request Routing & Escalation

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Keyword shortcuts** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist` immediately route to the correct tier without any model call.
2. **Heuristic rules** — Short prompts (≤4 words) with no known infrastructure targets default to `CHAT`. Prompts containing strategy triggers (`architect`, `refactor`, `ansible`, `playbook`, `systemd`, etc.) escalate to `STRATEGY`. Tool-related keywords (`deploy`, `restart`, `gpu`, `log`, `service`) route to `CODE`.
3. **Model inference** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to the Tier-0 router at `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`.

If the router call fails (timeout, network error), the script falls back to a final keyword check and defaults to `CODE`.

### C. Network Topology & Endpoints

From `config.py`, the canonical endpoints are:

| Service | URL | Purpose |
|---------|-----|---------|
| Tier-1 (local) | `http://127.0.0.1:8080/v1` | Default LLM for local scripts |
| Tier-0 Router | `http://192.168.1.116:8085/v1` | Prompt classification |
| Tier-2 Strategist | `http://192.168.1.128:8080/v1` | Deep reasoning |
| Vision | `http://192.168.1.128:8082/v1/chat/completions` | Image tasks |
| Tier-1 (remote) | `http://192.168.1.103:8080/v1` | Z170N LLM (alternate address) |

### D. Service Management

Per `profile_infra.yaml`, each node's `llama-server` runs as a **systemd unit** (`llama-server.service`) in `enabled` state. The infrastructure profile tracks both **defined** (operator intent) and **detected** (machine-observed) state, reporting `drift: none` when they match. Currently detected models align with defined roles:

- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-14b` on `:8080`
- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` on `:8080` (upgraded from the originally deployed 32B)

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► CHAT / CODE / STRATEGY
    │                                              │
    │◄─────────────────────────────────────────────┘
    │
    ├─ CHAT ──────► (handled locally or Tier-0 directly)
    ├─ CODE ──────► Tier-1 (maynard:8080) ──► 14B Coder response
    └─ STRATEGY ──► Tier-2 (agx-orin:8080) ──► 32B+ Strategist response
```

All responses flow back through the same OpenAI-compatible API contract, so downstream consumers (chat UIs, automation scripts, the `ai-master` orchestrator) don't need to know which tier served the request.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:28 AM EST.*
