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

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket activation. It only spins up when a request arrives on port 8082, keeping GPU memory free for the primary Tier-2 model otherwise.

---

## 3. How It Is Deployed & Wired Together

### A. Ansible Playbooks

Each tier has a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace (`bartowski` repo), starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from HuggingFace, notifies `Restart llama-server` handler |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA-enabled `llama-server` for 32B inference on port `8080` with 24,576 context |

All playbooks run with `become: true` (root privileges) and use `maynard` as the service owner.

### B. Request Routing & Escalation (`router_triage.py`)

The router implements a **three-stage classification pipeline**:

1. **Keyword overrides** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist`, or `@think` immediately route to the correct tier. Prompts ≥ 601 characters auto-escalate to `STRATEGY`.
2. **Heuristic triggers** — A list of strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`, etc.) and tool keywords (`hardware`, `deploy`, `git`, `service`, `gpu`, etc.) provide fast-path classification without calling the model.
3. **Model inference** — If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`. A 2.5-second timeout ensures the router never blocks; on failure, it falls back to keyword matching.

### C. Network Topology & Endpoints

From `config.py`, the client-side configuration maps each backend:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision on-demand endpoint |

### D. Service Management & Drift Detection

The `profile_infra.yaml` file tracks **defined** (operator intent) vs. **detected** (machine-observed) state for each node. For all three inference hosts, the profile confirms:

- **`agx-orin`**: `llama-server.service` defined as enabled on port 8080; detected as running with model `Qwen4-35B-A3B-UD-IQ4_XS`. Drift: **none**.
- **`maynard-Z170N-Gaming-5`**: `llama-server` defined and detected running on port 8080 with `qwen2.5-coder-14b`. Drift: **none**.
- **`orin-nano`**: Registered with role `tier-0-router`; service state tracked in profile.

Each node's roles are declared (`tier-1-fast-tactician`, `tier-2-deep-strategist`, `edge-ai-worker`) and confirmed by discovery, with future roles (e.g., `code-scout`, `vision-inference`, `ml-offload`) excluded from drift calculations.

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
                              └─ Vision tasks ──► agx-orin:8082 (socket-activated)
```

All backends speak the same OpenAI-compatible API, so the calling code only needs to swap the `base_url` — no other client changes required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:35 AM EST.*
