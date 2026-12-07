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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows large models that wouldn't fit on discrete GPUs. A 16 GB NVMe swapfile provides additional headroom.

### Vision Model (`agx-orin:8082`)

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket activation. It handles image understanding and vision tasks only when needed, avoiding permanent memory consumption.

---

## 3. How It Works End-to-End

### A. Request Routing & Escalation

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, the tier is forced immediately. Prompts ≥ 601 characters auto-escalate to `STRATEGY`.

2. **Keyword heuristics** — Strategy triggers (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force `STRATEGY`. Tool triggers (`hardware`, `ram`, `deploy`, `git`, `restart`, `service`, `gpu`, etc.) force `CODE`. Short prompts (≤ 4 words) with no known targets default to `CHAT`.

3. **LLM fallback** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. On timeout (2.5s) or failure, a final keyword check defaults to `STRATEGY` or `CODE`.

### B. Configuration & Endpoints

All endpoints are defined in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage model |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |

### C. Deployment via Ansible

Each tier is deployed by a dedicated playbook:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` dirs, unarchives precompiled ARM64 SM87 binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib`, notifies `Restart llama-server` handler on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA llama-server for 32B model at `/opt/llama.cpp`, downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf` |

### D. Service Management & Drift Detection

The `profile_infra.yaml` tracks **defined** (operator intent) vs. **detected** (machine-observed) state for each node:

- **`agx-orin`**: Defined role `tier-2-deep-strategist`, service `llama-server` on port `8080` (unit: `llama-server.service`, state: enabled). Detected model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — indicating a model upgrade beyond the original 32B deployment.
- **`maynard-Z170N-Gaming-5`**: Defined role `tier-1-fast-tactician`, service `llama-server` on port `8080` (state: enabled). Detected model: `qwen2.5-coder-14b`, state: running.
- **`orin-nano`**: Registered with hardware specs for the Jetson Orin Nano SoC.

Drift is reported as `none` when defined and detected states align. Future roles (e.g., `vision-inference`, `ml-offload`, `code-scout`) are tracked but excluded from drift calculations.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► CHAT / CODE / STRATEGY
    │                                              │
    │  CHAT ─────────────────────────────────────►│ (handled locally or Tier-0)
    │  CODE ─────────────────────────────────────►│ Tier-1 (maynard:8080)
    │  STRATEGY ─────────────────────────────────►│ Tier-2 (agx-orin:8080)
    │                                              │
    └── Vision tasks ────────────────────────────►│ agx-orin:8082 (on-demand)
```

All backends speak the same OpenAI-compatible API, so the calling code only needs to swap the base URL — no client-side model-specific logic required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:54 AM EST.*
