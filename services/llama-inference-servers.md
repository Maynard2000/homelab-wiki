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

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` model activated via systemd socket activation only when an image or vision task arrives. This avoids consuming GPU memory for the primary Tier-2 model during normal operation.

---

## 3. How It Is Deployed & Wired Together

### A. Request Routing & Escalation (`router_triage.py`)

The router script implements a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, the tier is assigned immediately without any model call.
2. **Keyword triggers** — Hardcoded trigger lists catch common patterns:
   - `STRATEGY` triggers: *architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd*
   - `CODE` triggers: *hardware, ram, deploy, git, restart, service, gpu, log, wiki, rag*, etc.
   - Prompts ≥ 601 characters auto-escalate to `STRATEGY`.
3. **Model inference** — If no keyword match fires, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

If the model call times out (2.5 s) or fails, the script falls back to keyword matching, defaulting to `CODE` if nothing matches.

### B. Ansible Deployment Playbooks

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` dirs; unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`; downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace; starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`; notifies `Restart llama-server` handler on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom; builds/deploys CUDA `llama-server` for 32B model at `/opt/llama.cpp`; downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf`; configures 24,576-token context on port `8080` |

### C. Network Topology & Port Map

```
┌─────────────────────────────────────────────────────────────────┐
│  Client / ai-master                                             │
│  config.py resolves URLs from .env                             │
└──────────┬──────────────┬──────────────────┬───────────────────┘
           │              │                  │
           ▼              ▼                  ▼
   orin-nano:8085   Z170N:8080        agx-orin:8080
   (Tier-0 Router)  (Tier-1 Coder)   (Tier-2 Strategist)
                                            │
                                            ▼
                                       agx-orin:8082
                                       (Vision, on-demand)
```

From `config.py`, the canonical endpoints are:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 coder |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |

### D. systemd & Service State

Per `profile_infra.yaml`, each node's `llama-server` runs as a **systemd unit** (`llama-server.service`) in `enabled` state. The profile tracks both *defined* intent and *detected* reality:

| Node | Defined Role | Detected Model | Drift |
|------|-------------|----------------|-------|
| `orin-nano` | `tier-0-router` | (not shown in truncated profile) | — |
| `maynard-Z170N-Gaming-5` | `tier-1-fast-tactician` | `qwen2.5-coder-14b` on `:8080` | None |
| `agx-orin` | `tier-2-deep-strategist` | `Qwen4-35B-A3B-UD-IQ4_XS` on `:8080` | None |

The AGX Orin's detected model (`Qwen4-35B-A3B`) differs from the playbook's configured model (`Qwen2.5-32B-Instruct`), indicating a manual upgrade or model swap occurred after initial deployment — the profile records this as *detected* state with no drift flag, meaning the operator has accepted the newer model as authoritative.

### E. Data Flow Summary

1. **Prompt arrives** at the client (e.g., `ai-master` or a chat interface).
2. **`router_triage.py`** classifies it → `CHAT`, `CODE`, or `STRATEGY`.
3. **Request is forwarded** to the appropriate `llama-server` endpoint via its OpenAI-compatible API.
4. **Response streams back** through the same path.

The entire stack is stateless from the client's perspective — any tier can be swapped by changing a single URL in `.env`, and all tiers speak the same API contract.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:27 UTC.*
