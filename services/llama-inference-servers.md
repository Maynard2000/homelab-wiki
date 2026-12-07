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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows large models that would not fit on discrete GPUs. A 16 GB NVMe swapfile (`/swapfile`) provides additional headroom.

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` model served via systemd socket activation on port `8082`. It only spins up when a vision request arrives, keeping GPU memory free for the primary Tier-2 model otherwise.

---

## 3. How It Works End-to-End

### A. Request Routing & Escalation (`router_triage.py`)

The router uses a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, the tier is assigned immediately without any model call.
2. **Keyword triggers** — Hardcoded trigger lists catch common patterns:
   - **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
   - **CODE triggers:** `hardware`, `ram`, `motherboard`, `spec`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `discover`, `service`, `node`, `gpu`, `display`, `result`, `detail`, `show`, `output`, `list`
   - Prompts ≥ 601 characters are auto-escalated to STRATEGY.
3. **LLM fallback** — If no keyword match fires, the first 500 characters of the prompt are sent to the Tier-0 model (`orin-nano:8085`) with a system prompt instructing it to reply with exactly one word. The call uses `max_tokens: 6`, `temperature: 0.0`, and a **2.5-second timeout**. If the model is unreachable or returns garbage, the router falls back to keyword matching and defaults to `CODE`.

### B. Configuration & Endpoints (`config.py`)

All endpoint URLs are centralized in `config.py` with environment-variable overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage model |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | RAG retrieval service |

### C. Deployment via Ansible

Each tier is provisioned by a dedicated playbook:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories; unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`; downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace; starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) from HuggingFace via Python `urllib`; uses `creates:` guard to skip if file already exists and exceeds 1 GB; notifies `Restart llama-server` handler |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile at `/swapfile` (if not present) for unified memory headroom; builds and deploys CUDA-enabled `llama-server` for the 32B model on port `8080` with 24,576-token context |

### D. Service State & Drift Detection (`profile_infra.yaml`)

The infrastructure profile tracks each node's **defined** (operator intent) vs. **detected** (machine-observed) state:

- **`agx-orin`** — Defined role: `tier-2-deep-strategist`. Detected model: `Qwen4-35B-A3B-UD-IQ4_XS` (a newer/larger model than the playbook's `Qwen2.5-32B`). Drift: **none** (no discovery gap recorded).
- **`maynard-Z170N-Gaming-5`** — Defined role: `tier-1-fast-tactician`. Detected model: `qwen2.5-coder-14b` on port `8080`. Drift: **none**.
- **`orin-nano`** — Registered with hardware specs for the Jetson Orin Nano. Runs the Tier-0 router.

All three nodes report `status: active` with zero drift between defined and detected states, confirming the stack is healthy and aligned with operator intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:26 UTC.*
