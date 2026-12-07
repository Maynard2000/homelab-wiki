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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows large models that would not fit on discrete GPUs. A 16 GB NVMe swapfile provides additional headroom.

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` model served via systemd socket activation on port `8082`. It only spins up when an image or vision task arrives, keeping GPU/RAM resources free otherwise.

---

## 3. How It Is Deployed & Wired Together

### A. Deployment via Ansible Playbooks

Each tier is provisioned by a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories; unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`; downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace; starts `llama-server` on port `8085`. |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) from HuggingFace via a Python helper script; notifies `Restart llama-server` handler on model change; serves on port `8080`. |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom; builds/deploys CUDA `llama-server` for 32B inference; configures 24,576-token context; serves on port `8080`. |

All playbooks run with `become: true` (root privileges) and target models stored under `/opt/models`.

### B. Request Routing & Escalation

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Keyword shortcuts** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist`, or `@think` immediately route to the correct tier. Prompts ≥ 601 characters auto-escalate to `STRATEGY`.
2. **Heuristic triggers** — A list of strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`, etc.) and tool keywords (`hardware`, `deploy`, `git`, `service`, etc.) provide fast-path classification without calling any model.
3. **LLM fallback** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0` for deterministic single-word output. A 2.5-second timeout applies; on failure, it falls back to keyword matching.

### C. Network Topology & Data Flow

From `config.py`, the client-side endpoints are:

| Service | URL | Purpose |
|---------|-----|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model (on-demand) |

The flow is: **Client → `router_triage.py` → classify → forward to Tier-1 or Tier-2**. The Tier-0 model itself is only invoked when heuristics cannot decide.

### D. Service Management & Drift Detection

Per `profile_infra.yaml`, each node tracks **defined** (operator intent) vs. **detected** (machine-observed) state:

- **`agx-orin`**: Defined role `tier-2-deep-strategist` with `llama-server.service` on port `8080`. Detected model: `Qwen4-35B-A3B-UD-IQ4_XS` (newer than the playbook's `Qwen2.5-32B`). Drift: **none** — both defined and detected are `active`.
- **`maynard-Z170N-Gaming-5`**: Defined role `tier-1-fast-tactician` with `llama-server` on port `8080`. Detected model: `qwen2.5-coder-14b`. Drift: **none**.
- **`orin-nano`**: Registered with roles and services defined; serves the Tier-0 router on port `8085`.

All three nodes report `status: active` with `drift: none`, confirming the deployed stack matches operator intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:40 PM EST.*
