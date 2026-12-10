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
| Qdrant vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Mapper | `orin-nano` (`192.168.1.116`) | `8003` |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

### Loaded Models (detected)

- **Tier-0** (`orin-nano:8085`): `qwen2.5-3b-instruct`
- **Tier-1** (`maynard-Z170N-Gaming-5:8080`): `qwen2.5-coder-7b`
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

---

## 2. What Each Service Does (Plain English)

### Tier-0 — Prompt Router (`orin-nano:8085`)

A lightweight 3B-parameter model whose **only job** is to classify an incoming user prompt into one of three tiers: **CHAT**, **CODE**, or **STRATEGY**. It runs `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0` — it never generates prose, just a single classification word. The Python script `router_triage.py` wraps this model with heuristic fast-paths (keyword triggers, prompt length, explicit `@tier` tags) so the 3B model is only invoked when heuristics are ambiguous.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A 7B coder model (`qwen2.5-coder-7b`) running on a GTX 1080 Ti. Handles **CODE-tier** requests: single-file scripts, shell commands, tool lookups, git operations, status checks, and memory/RAG searches. Fast enough for interactive use, smart enough for routine coding tasks.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A 35B MoE model (`Qwen4-35B-A3B-UD-IQ4_XS`) running on the Jetson AGX Orin's 32 GB unified memory. Handles **STRATEGY-tier** requests: architecture design, multi-file refactoring, Ansible playbook authoring, root-cause diagnosis, and system planning. This is the heaviest tier — slow but capable of deep reasoning.

### Supporting Services

- **RAG** (`agx-orin:8002`): Retrieval-augmented generation service (`raphael-rag.service`) that provides document context to inference calls.
- **Qdrant** (`agx-orin:6333`): Vector database (`qdrant.service`) storing embeddings for semantic search.
- **Vision** (`agx-orin:8082`): On-demand vision model endpoint (planned/future role: `vision-inference`).
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint.
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint.
- **Mapper** (`orin-nano:8003`): Network/service mapping utility.

---

## 3. How It's Deployed & Wired Together

### Systemd Units

Each inference node runs `llama-server` as a systemd service:

- **`agx-orin`**: `llama-server.service` (port `8080`), `raphael-rag.service` (port `8002`), `qdrant.service` (port `6333`) — all `enabled` and `running`.
- **`maynard-Z170N-Gaming-5`**: `llama-server.service` (port `8080`) — `enabled` and `running`.
- **`orin-nano`**: Router model on port `8085`, plus STT/TTS/Mapper services.

### Configuration Flow (`config.py`)

All service URLs are defined in `config.py` with environment variable overrides:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`
- `RAG_URL` → `http://192.168.1.128:8002`
- `MAPPER_URL` → `http://192.168.1.116:8003`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Request Routing Logic (`router_triage.py`)

1. **Heuristic fast-path**: Explicit `@router`/`@3b` → CHAT; `@14

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:35 PM EST.*
