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

A `Qwen2.5-VL-7B` model activated via systemd socket activation only when an image or vision task arrives. This avoids keeping a second model resident in memory during normal text-only operations.

---

## 3. How It Is Deployed & Wired Together

### A. Ansible Playbook Deployment

Each tier is provisioned by a dedicated Ansible playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace, starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`, notifies `Restart llama-server` handler |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B model at `/opt/llama.cpp`, serves on port `8080` with 24,576 context |

All playbooks run with `become: true` (root privileges) and target the `maynard` user for file ownership.

### B. Request Routing & Escalation (`router_triage.py`)

The router implements a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, it routes directly without model inference. Prompts ≥ 601 characters auto-escalate to `STRATEGY`.

2. **Keyword triggers** — Hardcoded trigger lists catch obvious cases:
   - `STRATEGY` triggers: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`
   - `CODE` triggers: `hardware`, `ram`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `wiki`, `rag`, etc.

3. **Model inference** — If no keyword match, the prompt (truncated to 500 chars) is sent to `orin-nano:8085/v1/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The 3B model returns exactly one word. A 2.5-second timeout applies; on failure, the system falls back to keyword matching (defaulting to `STRATEGY` if strategy triggers exist, otherwise `CODE`).

### C. Network Topology & Endpoints

From `config.py`, the client-side configuration maps each backend:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model (on-demand) |

### D. Service Management & Drift Detection

The `profile_infra.yaml` file tracks **defined intent** vs. **detected reality** for each node:

- **`agx-orin`**: Defined as `llama-server.service` on port `8080` (enabled). Detected running with `Qwen4-35B-A3B-UD-IQ4_XS` model. Drift: **none**.
- **`maynard-Z170N-Gaming-5`**: Defined `llama-server` on port `8080` (enabled). Detected running `qwen2.5-coder-14b`. Drift: **none**.
- **`orin-nano`**: Registered with role `tier-0-triage-router`.

The profile uses a `defined / detected / future` state model where `defined` is operator-authored intent, `detected` is machine-observed reality refreshed by discovery, and `future` represents planned work excluded from drift calculations.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──keyword──▶ Direct route (no model call)
    │
    │ (no keyword match)
    ▼
orin-nano:8085 (Tier-0, 3B) ──▶ Returns CHAT | CODE | STRATEGY
    │
    ├─ CHAT ──────▶ (handled locally or Tier-0)
    ├─ CODE ──────▶ maynard-Z170N:8080 (Tier-1, 14B Coder)
    └─ STRATEGY ──▶ agx-orin:8080 (Tier-2, 32B+)
                         │
                         └─ vision task? ──▶ agx-orin:8082 (socket-activated)
```

All backends speak the same OpenAI-compatible API, so the calling code only needs to swap the `base_url` — no other protocol changes required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:30 UTC.*
