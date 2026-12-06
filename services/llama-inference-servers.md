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

All three tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — in under 2.5 seconds. This keeps expensive models free for work that actually needs them.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A 14B coding-specialist model running on a dedicated GPU. It handles single-file scripts, shell commands, syntax fixes, git operations, and any task tagged as `CODE` by the router. The 1080 Ti's 11 GB VRAM comfortably fits the Q4_K_M quantization (~9 GB).

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to run entirely on-GPU without PCIe transfer overhead.

### Vision Endpoint (`agx-orin:8082`)

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket. It spins up only when an image or vision task arrives, then shuts down to free memory for the primary Tier-2 model.

---

## 3. How It Is Deployed & Wired Together

### A. Ansible Playbooks

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models`, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace, starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`, notifies `llama-server` restart on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom, builds/deploys CUDA `llama-server` for 32B model at `/opt/llama.cpp`, serves on port `8080` with 24,576 context |

All playbooks run with `become: true` (root privileges) and use the `maynard` user for file ownership.

### B. Request Routing & Escalation Flow

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Explicit overrides** — User tags like `@router`, `@3b` force `CHAT`; `@14b`, `@tactician` force `CODE`; `@32b`, `@35b`, `@strategist`, `@think` force `STRATEGY`. Prompts ≥601 characters auto-escalate to `STRATEGY`.

2. **Keyword triggers** — A hardcoded list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) routes to `STRATEGY`. Tool-oriented keywords (`hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`) route to `CODE`.

3. **LLM classification** — If no keyword matches, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the tier keyword. If the LLM call times out (2.5s) or fails, the script falls back to keyword matching with a `STRATEGY` default.

### C. Network Topology & Ports

From `config.py`, the client-side configuration maps each backend:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 Fast Tactician on `maynard` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 Deep Strategist on `agx-orin` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision endpoint on `agx-orin` |

All endpoints use the OpenAI-compatible `/v1/chat/completions` interface. The `LLM_HOST`/`LLM_PORT` defaults (`127.0.0.1:8080`) suggest a local proxy or direct Tier-1 binding for same-host clients.

### D. Systemd & Service State

Per `profile_infra.yaml`, each node's `llama-server` runs as a **systemd unit** (`llama-server.service`) in `enabled` state. The infrastructure profile tracks both **defined** (operator intent) and **detected** (machine-observed) state, reporting `drift: none` across all three nodes — meaning deployed services match declared intent.

The AGX Orin's vision model (`:8082`) is configured as `on-demand` via systemd socket activation, meaning `systemd` listens on port 8082 and only spawns the `llama-server` process when a connection arrives.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► CHAT / CODE / STRATEGY
    │
    ├─ CHAT ──────────► (handled locally or Tier-0 directly)
    ├─ CODE ──────────► Tier-1 (maynard:8080) ──► Qwen2.5-Coder-14B
    └─ STRATEGY ──────► Tier-2 (agx-orin:8080) ──► Qwen2.5-32B / Qwen4-35B
                              │
                              └─ (vision tasks) ──► agx-orin:8082 ──► Qwen2.5-VL-7B
```

This architecture ensures that simple queries never consume GPU cycles on the 32B model, coding tasks stay on the dedicated 1080 Ti, and only complex architectural work hits the AGX Orin's unified memory — keeping the entire stack responsive and resource-efficient.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:15 UTC.*
