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

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — which the Python router uses to dispatch the request. The triage logic in `router_triage.py` first applies **keyword heuristics** (e.g., `@router`, `@32b`, trigger words like "refactor" or "deploy") before falling back to the 3B model itself with a 2.5-second timeout. If the model is unreachable, it defaults to `STRATEGY` for architecture keywords or `CODE` otherwise.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti. This is the workhorse for **code generation, shell commands, tool lookups, and operational tasks** — anything that needs speed over depth. Deployed via the `z170n.yml` Ansible playbook, it compiles llama.cpp from source with CUDA support and runs as a systemd service.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heaviest tier, currently running `Qwen4-35B-A3B-UD-IQ4_XS` (a sharded GGUF model) on the Jetson AGX Orin's unified memory. This tier handles **architecture decisions, multi-file refactoring, Ansible playbook authoring, and root-cause diagnosis**. The `deploy-orin-llm.yml` playbook provisions a 16 GB NVMe swapfile at `/swapfile` to give the model headroom beyond physical RAM, sets context size to 16384 tokens, and manages the full build-and-deploy lifecycle.

### Supporting Services

- **Vision** (`agx-orin:8082`) — on-demand image/multimodal inference, listed as a future role in `profile_infra.yaml`.
- **STT** (`orin-nano:8001`) — speech-to-text transcription endpoint.
- **TTS** (`orin-nano:8880`) — text-to-speech synthesis endpoint.
- **RAG** (`agx-orin:8002`) — retrieval-augmented generation service for document search.
- **Mapper** (`orin-nano:8003`) — network/service discovery mapper.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-llm.yml` | `agx-orin` | Build llama.cpp, download GGUF, create swapfile, install systemd unit |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Configure GPU inference with GTX 1080 Ti |

The `deploy-orin-llm.yml` playbook follows this sequence:

1. **Swapfile creation** — checks for `/swapfile`, allocates 16 GB via `fallocate` if missing, sets `0600` permissions.
2. **llama.cpp compilation** — runs `cmake --build` with all available vCPUs, targeting the `llama-server` binary. Only rebuilds when the git checkout changes (`when: git_llama.changed`).
3. **Model download** — fetches the GGUF file from HuggingFace with a 1-hour timeout, owned by user `maynard`.
4. **Systemd unit** — copies a service file to `/etc/systemd/system/llama-server.service` and enables it.

### Routing & Data Flow

The client-side `config.py` defines all endpoint URLs as environment-variable-backed defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`

The `router_triage.py` script calls `ROUTER_URL/chat/completions` with a 6-token, zero-temperature request to the 3B model. Based on the returned tier word, the orchestrator dispatches the full prompt to the corresponding backend.

### Dynamic Node Extension

Recent commits added **dynamic LLM node support** via the `EXTRA_LLM_NODES` environment variable (parsed as JSON in `config.py`). This allows adding additional inference backends at runtime without code changes — each node needs an `id` and `url` field. The orchestrator also gained **mode-aware Auto routing** and dedicated Profile/Machines tabs for visualizing which nodes are active.

### Orchestrator Internals

The orchestrator

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:18 PM EST.*
