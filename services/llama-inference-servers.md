# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Node | Hardware | Role |
|------|----------|------|
| `orin-nano` (`192.168.1.116`) | NVIDIA Jetson Orin Nano | Tier-0 Router |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K + GTX 1080 Ti | Tier-1 Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin (32 GB) | Tier-2 Deep Strategist |

### Service Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B triage) | `orin-nano` (`192.168.1.116`) | `8085` |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | `8080` |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.128`) | `8080` |
| Vision (on-demand) | `agx-orin` (`192.168.1.128`) | `8082` |
| STT (speech-to-text) | `orin-nano` (`192.168.1.116`) | `8001` |
| TTS (text-to-speech) | `orin-nano` (`192.168.1.116`) | `8880` |
| RAG service | `agx-orin` (`192.168.1.128`) | `8002` |
| Mapper | `orin-nano` (`192.168.1.116`) | `8003` |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — which the orchestrator uses to route the full request to the correct backend. The router runs with `max_tokens: 6` and `temperature: 0.0` for deterministic, near-instant classification.

Before even calling the model, `router_triage.py` applies fast heuristic gates:

- **Explicit overrides** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
- **Keyword triggers** — architecture/refactor/ansible/systemd keywords force STRATEGY; hardware/status/git keywords force CODE.
- **Length gate** — prompts ≥ 601 characters auto-escalate to STRATEGY.
- **Short-prompt heuristic** — ≤ 4 words with no known target names → CHAT.

If all heuristics miss, the 3B model is consulted with a 2.5-second timeout. On failure, the system falls back to keyword matching (defaulting to CODE).

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti. This tier handles **CODE** requests: single-file scripts, shell commands, tool lookups, memory/history search, status checks, and git/file operations. It's the workhorse for day-to-day operational tasks — fast enough for interactive use, smart enough for code generation.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model, IQ4_XS quantized, split across 2 GGUF shards) on the Jetson AGX Orin's unified 32 GB memory. This tier handles **STRATEGY** requests: architecture design, multi-file surgery, Ansible playbooks, root-cause diagnosis, and system planning. The AGX Orin also hosts the **Vision** endpoint (`:8082`) and the **RAG** service (`:8002`) for retrieval-augmented generation.

> **Note:** The original deployment playbook (`deploy-orin-llm.yml`) provisioned `Qwen2.5-32B-Instruct-Q4_K_M` (~19.8 GB). The currently loaded model has since been upgraded to `Qwen4-35B-A3B-UD-IQ4_XS`.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-llm.yml` | `agx-orin` | Build & deploy llama-server |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | GPU inference node setup |

The `deploy-orin-llm.yml` playbook performs these key steps:

1. **Swapfile creation** — Allocates a 16 GB NVMe swapfile at `/swapfile` (mode `0600`) for unified memory headroom on the AGX Orin.
2. **llama.cpp build** — Compiles from source at `/opt/llama.cpp` using `cmake --build` with CUDA support, parallelized across all vCPUs.
3. **Model download** — Fetches GGUF models to `/opt/models/` (owned by `maynard:maynard`, mode `0644`).
4. **Systemd unit** — Installs `/etc/systemd/system/llama-server.service` (mode `0644`), ensuring the server starts on boot and restarts on failure.

### Configuration & Environment Wiring

All service URLs are centralized in `config.py` and resolved via environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`
- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`
- `RAG_URL` → `http://192.16

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:31 AM EST.*
