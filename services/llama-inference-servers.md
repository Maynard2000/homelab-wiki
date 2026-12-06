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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to run entirely on-GPU without PCIe transfer overhead.

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` vision-language model activated via systemd socket activation on port `8082`. It only spins up when an image/vision request arrives, keeping GPU memory free for the primary Tier-2 model otherwise.

---

## 3. How It Works End-to-End

### A. Request Routing & Escalation (`router_triage.py`)

The router uses a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, the tier is assigned immediately without any model call.
2. **Keyword heuristics** — A set of `strat_triggers` (e.g., "architect", "refactor", "ansible", "playbook") and `tool_triggers` (e.g., "hardware", "deploy", "restart", "log") map prompts to `STRATEGY` or `CODE` without hitting the model.
3. **Model inference** — If neither heuristic fires, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `orin-nano:8085` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. If the model call times out (2.5s) or fails, the system falls back to keyword matching, defaulting to `CODE`.

### B. Configuration & Endpoints (`config.py`)

All endpoint URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 coding |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 strategy |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision tasks |

### C. Deployment via Ansible

Each tier is provisioned by a dedicated playbook:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models`, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) from HuggingFace via Python `urllib`, with a size-check guard (skips if file > 1 GB already exists), notifies `Restart llama-server` handler |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B inference on port `8080` with 24,576 context |

### D. Service Management & Drift Detection

The `profile_infra.yaml` file tracks each node's **defined** (operator intent) vs. **detected** (machine-observed) state. For all three inference hosts, the profile confirms:

- **`agx-orin`**: `llama-server.service` is `enabled` and `running` on port `8080`, with `Qwen4-35B-A3B-UD-IQ4_XS` currently loaded (a newer model than the originally deployed 32B).
- **`maynard-Z170N-Gaming-5`**: `llama-server` is `running` on port `8080` with `qwen2.5-coder-14b` loaded.
- **Drift status**: `none` for all nodes — defined and detected states are in sync.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► Tier-0 (orin-nano:8085) ──► CHAT / CODE / STRATEGY
    │                                              │
    │  CHAT ──────────────────────────────────────┘──► Tier-0 handles directly
    │  CODE ──────────────────────────────────────────► Tier-1 (maynard:8080)
    │  STRATEGY ─────────────────────────────────────► Tier-2 (agx-orin:8080)
    │
    └──► Vision requests ────────────────────────────► agx-orin:8082 (socket-activated)
```

All responses flow back through the same OpenAI-compatible API contract, so downstream consumers (chat UIs, automation scripts, tool-calling loops) don't need to know which tier handled the request.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:31 UTC.*
