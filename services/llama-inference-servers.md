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

- **Tier-0** (`orin-nano:8085`): `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1** (`maynard-Z170N-Gaming-5:8080`): `qwen2.5-coder-7b`
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

---

## 2. What Each Service Does

### Tier-0 — Router (`orin-nano:8085`)

A lightweight 3B-parameter model that performs **prompt classification only**. The `router_triage.py` script sends every incoming prompt to this endpoint with a system message instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Before even calling the model, the router applies fast heuristic rules:

- **Explicit mentions** like `@router`, `@14b`, `@32b`, `@strategist` force a tier.
- **Keyword triggers** (e.g., "refactor", "ansible", "root cause") escalate to STRATEGY.
- **Tool triggers** (e.g., "status", "restart", "git", "rag") route to CODE.
- **Short, generic prompts** (≤4 words, no known targets) default to CHAT.
- If heuristics are ambiguous, the 3B model is called with `max_tokens: 6` and `temperature: 0.0` for a deterministic classification.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A **Qwen2.5-Coder** model running on a GTX 1080 Ti (11 GB VRAM). This tier handles single-file scripts, shell commands, tool-calling loops, log compression, and code scouting. The systemd unit (`tune-z170n-coder.yml` playbook) configures:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--parallel 1` (single concurrent request)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit VRAM)
- `-fa on` (Flash Attention enabled)
- `--jinja --chat-template-file` (Jinja2 chat template for proper formatting)
- `Restart=always` with `RestartSec=5` for automatic recovery

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A **Qwen4-35B-A3B** model (Mixture-of-Experts architecture, 3B active parameters) running on the Jetson AGX Orin's 32 GB unified memory. This tier handles complex architecture decisions, root-cause diagnostics, multi-file code surgery, and Ansible playbook generation. It uses the same `llama-server` configuration pattern as Tier-1 but with a much larger model file split across two GGUF shards.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image analysis request arrives.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint at `/v1/audio/transcriptions`.
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis at `/v1/audio/speech`.
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service (`raphael-rag.service`) that queries Qdrant for relevant context.
- **Qdrant** (`agx-orin:6333`): Vector database storing embeddings for semantic search.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service for node discovery.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each inference backend is managed by an Ansible playbook in `homelab-iac/playbooks/`:

- `z170n.yml` — deploys Tier-1 on `maynard-Z170N-Gaming-5`
- `tune-z170n-coder.yml` — tunes the Tier-1 systemd unit (model path, context size, cache settings)

Playbooks template the systemd unit file with variables (`{{ model_path }}`, `{{ bind_port }}`, `{{ ctx_size }}`, `{{ template_path }}`), then use a handler to `daemon_reload` and restart the service on change.

### Configuration Flow

All service URLs are centralized in `config.py`, which reads from environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:15 PM EST.*
