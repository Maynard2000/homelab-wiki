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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory is the key enabler — it trades throughput for capacity. A 16 GB NVMe swapfile is provisioned for additional headroom.

### Vision Endpoint (`agx-orin:8082`)

An on-demand `Qwen2.5-VL-7B` instance activated via systemd socket. It only spins up when an image/vision request arrives, keeping the GPU free for text inference otherwise.

---

## 3. How It's Deployed & Wired Together

### A. Ansible Playbooks

Each tier has a dedicated playbook in `homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models` directories, unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace, starts on port `8085` |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib` from HuggingFace (bartowski repo), notifies `Restart llama-server` handler on change |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile (`/swapfile`) for unified memory headroom, builds/deploys CUDA `llama-server` for 32B model at `/opt/llama.cpp`, serves on port `8080` with 24,576 context |

All playbooks run with `become: true` (root), target the `maynard` user for file ownership, and store models under `/opt/models`.

### B. Request Routing & Escalation

The `router_triage.py` script implements a **three-stage classification pipeline**:

1. **Keyword overrides** — Explicit mentions like `@router`, `@14b`, `@32b`, `@strategist`, or `@think` force a tier. Prompts ≥601 characters auto-escalate to `STRATEGY`.
2. **Heuristic triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`, etc.) route to Tier-2. Tool/hardware keywords (`hardware`, `deploy`, `git`, `service`, `gpu`, etc.) route to Tier-1. Short prompts (≤4 words) with no known targets default to `CHAT`.
3. **LLM fallback** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to the Tier-0 router at `ROUTER_URL` (`http://192.168.1.116:8085/v1/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies; on failure, it falls back to keyword matching.

### C. Network Topology & Endpoints

From `config.py`, the canonical endpoints are:

| Service | URL | Purpose |
|---------|-----|---------|
| Tier-0 Router | `http://192.168.1.116:8085/v1` | Prompt classification |
| Tier-1 (Z170N) | `http://192.168.1.103:8080/v1` | Coding tasks |
| Tier-2 (AGX Orin) | `http://192.168.1.128:8080/v1` | Deep reasoning |
| Vision | `http://192.168.1.128:8082/v1/chat/completions` | Image tasks |
| STT | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| TTS | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| RAG | `http://192.168.1.116:8002` | Retrieval-augmented generation |

### D. Service Management & Drift Detection

The `profile_infra.yaml` file tracks **defined** (operator intent) vs. **detected** (machine-observed) state for each node. All three inference hosts report `drift: none` — defined and detected states match. Systemd units (`llama-server.service`) are enabled on both `agx-orin` and `maynard-Z170N-Gaming-5`. The profile also records loaded models at runtime: `qwen2.5-coder-14b` on Z170N and `Qwen4-35B-A3B-UD-IQ4_XS` on AGX Orin, confirming the stack is live and serving.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:21 AM EST.*
