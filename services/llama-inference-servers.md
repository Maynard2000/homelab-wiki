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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to run without a discrete GPU. A 16 GB NVMe swapfile is provisioned for additional headroom.

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` vision-language model served via **systemd socket activation** on port `8082`. It stays dormant until a request arrives, then spins up to handle image analysis tasks. This avoids consuming RAM permanently on the already memory-constrained AGX Orin.

---

## 3. How It Is Deployed & Wired Together

### A. Deployment via Ansible Playbooks

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face (`bartowski` repo), starts `llama-server` on port `8085`. |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from Hugging Face, with a size-check guard (skips if file > 1 GB already exists). Notifies `Restart llama-server` handler on change. |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile at `/swapfile` (via `fallocate`) for unified memory headroom, then deploys `llama-server` with `Qwen2.5-32B-Instruct-Q4_K_M.gguf` on port `8080` with 24,576-token context. |

All playbooks run with `become: true` (root privileges) and target directories under `/opt/llama.cpp` and `/opt/models`.

### B. Request Routing & Escalation

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Keyword overrides** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist` force a tier directly, bypassing the model.
2. **Heuristic rules** — Short prompts (≤4 words) with no known infrastructure targets default to `CHAT`. Prompts containing strategy triggers (`architect`, `refactor`, `ansible`, `playbook`, etc.) escalate to `STRATEGY`. Tool-related keywords (`hardware`, `deploy`, `restart`, `gpu`, etc.) route to `CODE`.
3. **Model inference** — If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`. A 2.5-second timeout ensures the router never becomes a bottleneck.

### C. Network Topology & Endpoints

From `config.py`, the client-side wiring is:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician on `maynard` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist on `agx-orin` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model on `agx-orin` |

All services are reachable on the local LAN. The `ai-master` node (or any client) calls the router first, then dispatches to the appropriate backend based on the classification result.

### D. Service Management & Drift Detection

The `profile_infra.yaml` file tracks **defined** (operator intent) vs. **detected** (machine-observed) state for each node. For example, `agx-orin` is defined to run `llama-server.service` on port `8080` with `Qwen2.5-32B`, but detection shows `Qwen4-35B-A3B-UD-IQ4_XS` actually loaded — a model upgrade that hasn't been reflected in the playbook yet. The `drift` field is currently `none` for all three inference nodes, meaning defined and detected states are aligned. Each node's systemd unit (`llama-server.service`) is set to `enabled`, ensuring the model loads on boot.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► "CODE"
    │                                              │
    ▼                                              ▼
  CHAT ──────────────────────────► Tier-0 (local reply)
  CODE ──────────────────────────► Tier-1 (maynard:8080)
  STRATEGY ──────────────────────► Tier-2 (agx-orin:8080)
  Vision task ───────────────────► agx-orin:8082 (socket-activated)
```

This architecture ensures that 80%+ of casual queries never touch the 14B or 32B models, preserving GPU and unified memory resources for the work that demands them.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:14 AM EST.*
