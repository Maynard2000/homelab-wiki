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

## 2. What Each Service Does (Plain English)

### Tier-0 — Router (`orin-nano:8085`)

The **cheapest, fastest brain** in the stack. It runs a small 3B-parameter model whose only job is to read an incoming prompt and classify it into one of three buckets:

- **CHAT** — greetings, simple Q&A, no tools needed.
- **CODE** — single-file scripts, shell commands, tool lookups, status checks.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis.

The router uses a hybrid approach: **keyword heuristics first** (e.g., `@router`, `@14b`, `@32b` tags, trigger words like "refactor" or "deploy"), then falls back to a **2.5-second LLM call** with `max_tokens: 6` and `temperature: 0.0` for ambiguous prompts. If the LLM call times out, it defaults to CODE.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A **coding workhorse** running `Qwen2.5-Coder-14B` on a GTX 1080 Ti (11 GB VRAM). Configured with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV cache to fit in VRAM)
- `-fa on` (Flash Attention enabled)
- `--parallel 1` (single concurrent request)
- `--jinja --chat-template-file` (proper chat formatting)

Handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The **heavyweight reasoner** running `Qwen4-35B-A3B` on the Jetson AGX Orin's 32 GB unified memory. Same context size (24K) and KV cache quantization as Tier-1, but with a much larger model. Handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image needs analysis.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint.
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint.
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by **Qdrant** (`:6333`) for vector similarity search over documentation and wiki content.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each tier is provisioned by a dedicated Ansible playbook:

- `lab-runner/playbooks/tune-z170n-coder.yml` — deploys the Tier-1 systemd unit on `maynard-Z170N-Gaming-5`
- `homelab-iac/playbooks/z170n.yml` — infrastructure-level configuration

The playbook templates a **systemd service unit** with Jinja2 variables (`{{ model_path }}`, `{{ ctx_size }}`, `{{ bind_port }}`, etc.), then uses a handler to `daemon_reload` and restart `llama-server`.

### Request Flow

1. **Client** sends a prompt to the harness.
2. **`router_triage.py`** calls `classify_tier(prompt)`:
   - Checks for explicit `@tag` overrides first.
   - Applies keyword heuristics (strategy triggers, tool triggers, word count).
   - If ambiguous, POSTs to `ROUTER_URL` (`orin-nano:8085/v1/chat/completions`) with a 6-token classification prompt.
3. **Result** (`CHAT`, `CODE`, or `STRATEGY`) determines which backend URL receives the full request:
   - `CHAT` → Tier-0 (`orin-nano:8085`)
   - `CODE` → Tier-1 (`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:12 AM EST.*
