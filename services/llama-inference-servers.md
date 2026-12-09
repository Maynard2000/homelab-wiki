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

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — which the Python router uses to dispatch the request. The router also applies **keyword-based fast paths** before ever calling the model: explicit `@router`/`@3b` tags force CHAT, `@14b`/`@tactician` force CODE, and `@32b`/`@strategist`/`@think` (or prompts ≥ 601 characters) force STRATEGY. If no keyword matches, the 3B model is consulted with a 2.5-second timeout and `max_tokens: 6`.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti (11 GB VRAM). This is the **workhorse for code generation, shell commands, tool lookups, and status checks** — tasks that need speed over depth. Deployed via the `z170n.yml` Ansible playbook, which compiles llama.cpp with CUDA support and manages the systemd unit.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heaviest tier. Originally deployed with `Qwen2.5-32B-Instruct-Q4_K_M.gguf` (~19.8 GB) via `deploy-orin-llm.yml`, the node now runs **`Qwen4-35B-A3B-UD-IQ4_XS`** (a newer, larger model detected in `profile_infra.yaml`). The playbook provisions a **16 GB NVMe swapfile** at `/swapfile` to give the Jetson's unified memory headroom for large models. Context size is set to 16,384 tokens. This tier handles architecture decisions, multi-file refactoring, Ansible playbook authoring, and root-cause diagnosis.

### Supporting Services

- **Vision** (`agx-orin:8082`) — on-demand image analysis endpoint.
- **STT** (`orin-nano:8001`) — speech-to-text transcription at `/v1/audio/transcriptions`.
- **TTS** (`orin-nano:8880`) — text-to-speech synthesis at `/v1/audio/speech`.
- **RAG** (`agx-orin:8002`) — retrieval-augmented generation for knowledge lookups.
- **Mapper** (`orin-nano:8003`) — network/service discovery mapper.

---

## 3. How It's Deployed & Wired Together

### Deployment Pipeline

Each node is provisioned by a dedicated Ansible playbook:

- **`deploy-orin-llm.yml`** → targets `agx-orin`. Creates a 16 GB swapfile, clones and compiles llama.cpp with CUDA (`cmake --build`), downloads the GGUF model to `/opt/models/`, and installs a systemd unit at `/etc/systemd/system/llama-server.service`.
- **`z170n.yml`** → targets `maynard-Z170N-Gaming-5`. Configures the GTX 1080 Ti inference node with llama.cpp + CUDA.

### Request Flow

1. A prompt arrives at the **orchestrator**, which calls `classify_tier()` in `router_triage.py`.
2. The router first checks for **explicit `@` tags** and keyword triggers (e.g., "ansible", "refactor", "diagnose" → STRATEGY; "status", "deploy", "git" → CODE).
3. If ambiguous, it POSTs the prompt (truncated to 500 chars) to `orin-nano:8085/v1/chat/completions` with `temperature: 0.0` and `max_tokens: 6`.
4. The response is parsed for `CHAT`, `CODE`, or `STRATEGY`. On timeout or error, it **falls back to STRATEGY** if architecture keywords are present, otherwise defaults to CODE.
5. The orchestrator routes to the corresponding `*_LLM_URL` endpoint — all OpenAI-compatible.

### Configuration

All URLs are defined in `config.py` with environment variable overrides:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL`, `STT_URL`, `TTS_URL`, `RAG_URL`, `MAPPER_URL` — each pointing to their respective host/port.

### Recent Changes

- **4-zone KV cache architecture** added to the orchestrator with thread lifecycle management and a context-aware `create_tool` gate.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:24 AM EST.*
