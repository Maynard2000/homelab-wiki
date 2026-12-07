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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows large models that would not fit on discrete GPUs. A 16 GB NVMe swapfile is provisioned for additional headroom.

### Vision Endpoint (`agx-orin:8082`)

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket activation. It only spins up when a request arrives on port 8082, keeping GPU/RAM resources free otherwise. Used for image analysis and vision-language tasks.

---

## 3. How It Is Deployed & Wired Together

### A. Ansible Playbooks

Each tier has a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`, triggers `Restart llama-server` handler on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B inference, downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf` |

All playbooks run with `become: true` (root privileges) and use the `maynard` user as file owner.

### B. Request Routing & Escalation (`router_triage.py`)

The router implements a **multi-stage classification pipeline**:

1. **Keyword overrides** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist` force a tier directly.
2. **Heuristic triggers** — Prompts ≥601 characters or containing words like "architect", "refactor", "ansible", "playbook" are routed to `STRATEGY`. Short prompts (≤4 words) without known targets go to `CHAT`.
3. **Tool-trigger keywords** — Words like "hardware", "deploy", "restart", "service", "gpu" route to `CODE`.
4. **LLM fallback** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`.
5. **Default fallback** — On timeout or error, falls back to keyword matching; defaults to `CODE` if nothing matches.

### C. Network Topology & Ports

From `config.py`, the client-side configuration maps:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision endpoint |
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local default (Tier-1 when co-located) |

### D. Systemd & Service Management

Per `profile_infra.yaml`, each node's `llama-server` runs as a **systemd service** (`llama-server.service`) in `enabled` state. The infrastructure profile tracks both **defined** (operator intent) and **detected** (machine-observed) state, reporting `drift: none` when they match. The vision model on `agx-orin` uses **socket activation** (`state: on-demand`) — systemd starts the process only when port 8082 receives traffic.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► CHAT / CODE / STRATEGY
    │                                              │
    │  CHAT ──────────────────────────────────────┘──► (handled locally or Tier-0)
    │  CODE ──────────────────────────────────────────► Tier-1 (maynard:8080)
    │  STRATEGY ─────────────────────────────────────► Tier-2 (agx-orin:8080)
    │
    └── Vision tasks ────────────────────────────────► agx-orin:8082 (on-demand)
```

All backends speak the same OpenAI-compatible API, so the calling code swaps URLs without changing request/response handling.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:51 PM EST.*
