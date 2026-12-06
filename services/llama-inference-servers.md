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

A `Qwen2.5-VL-7B` model served via systemd socket activation. It spins up only when an image/vision request arrives, then shuts down — saving precious unified memory for the primary Tier-2 model.

---

## 3. How It Is Deployed & Wired Together

### A. Ansible Playbooks (Deployment)

Each tier has a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib`, notifies `llama-server` service to restart on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B model at `/opt/llama.cpp`, downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf` |

All playbooks run with `become: true` (root privileges) and target user `maynard`.

### B. Request Routing & Escalation (`router_triage.py`)

The router implements a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, it routes directly without any model call. Prompts ≥601 characters auto-escalate to `STRATEGY`.

2. **Keyword triggers** — Hardcoded trigger lists catch common patterns:
   - `STRATEGY` triggers: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`
   - `CODE` triggers: `hardware`, `ram`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `wiki`, `rag`, etc.

3. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`. On timeout (2.5s) or failure, it falls back to keyword matching with a `STRATEGY` default.

### C. Network Topology & Ports

From `config.py`, the client-side configuration maps each backend:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on `orin-nano` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician on `maynard` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist on `agx-orin` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model on `agx-orin` |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text on `orin-nano` |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech on `orin-nano` |
| `RAG_URL` | `http://192.168.1.116:8002` | RAG retrieval on `orin-nano` |

### D. Service State & Drift Detection

The `profile_infra.yaml` file tracks **defined** (operator intent) vs. **detected** (machine-observed) state for each node. All three inference hosts currently show `drift: none` — meaning the running services match the Ansible-defined configuration. The profile also records which model is loaded on each port (e.g., `:8080 -> qwen2.5-coder-14b` on `maynard`, `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS` on `agx-orin`).

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──keyword match──▶ Direct route
    │                                 │
    │ (no match)                      │
    ▼                                 ▼
Tier-0 (orin-nano:8085)        CHAT → Tier-1
    │                           CODE → Tier-1
    │ returns CHAT/CODE/        STRATEGY → Tier-2
    │ STRATEGY
    ▼
Route to appropriate tier ──▶ OpenAI-compatible response
```

The entire stack is self-contained on the local network (`192.168.1.x`), with no external API dependencies. All models are GGUF-quantized and served via `llama-server`'s built-in OpenAI-compatible endpoint, ensuring any OpenAI SDK client works without modification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:41 UTC.*
