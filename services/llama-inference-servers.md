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

A lightweight 3B-parameter model whose **only job** is to classify incoming prompts into one of three buckets: `CHAT`, `CODE`, or `STRATEGY`. It never answers the user directly. The Python script `router_triage.py` first applies fast heuristic rules (keyword triggers, explicit `@mentions` like `@router`, `@14b`, `@32b`, prompt length ≥ 601 chars). If heuristics are ambiguous, it sends the prompt to the 3B model with a strict system message and `max_tokens: 6`, expecting a single-word reply. A 2.5-second timeout and fallback-to-CODE logic keep latency minimal.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `Qwen2.5-Coder-14B-Instruct` (alias `qwen2.5-coder-14b`) on a GTX 1080 Ti with 11 GB VRAM. This tier handles **rapid coding tasks, tool-calling loops, log compression, and scouting code slices**. The systemd unit (`tune-z170n-coder.yml` playbook) configures:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` tokens
- `--parallel 1` (single concurrent request)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit 11 GB VRAM)
- `-fa on` (Flash Attention enabled)
- `--jinja` with a custom chat template file
- `Restart=always` / `RestartSec=5` for self-healing

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model with 3B active parameters) on the Jetson AGX Orin's 32 GB unified memory. This tier handles **complex architecture decisions, root-cause diagnostics, multi-file code surgery, and Ansible playbook design**. Configuration mirrors Tier-1: 24,576 context, `q8_0` KV-cache, Flash Attention, `--parallel 1`.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image analysis request arrives.
- **STT** (`orin-nano:8001`): Speech-to-text endpoint at `/v1/audio/transcriptions`.
- **TTS** (`orin-nano:8880`): Text-to-speech endpoint at `/v1/audio/speech`.
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service (`raphael-rag.service`) that queries Qdrant for relevant context.
- **Qdrant** (`agx-orin:6333`): Vector database storing embeddings for semantic search.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each tier is provisioned through dedicated playbooks in `homelab-iac/`:

- **`z170n.yml`** — Deploys the Tier-1 `llama-server` systemd unit on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`** — Manages the coder model configuration, including the full `[Service]` block with `ExecStart`, GPU layer count, context size, and KV-cache quantization. A `notify: Restart llama-server` handler triggers `daemon_reload` + restart on config changes.

### Request Flow

1. **Client** sends a prompt to the harness.
2. **`router_triage.py`** classifies the prompt (heuristics → 3B model → fallback).
3. **CHAT** → Tier-0 (`orin-nano:8085`) answers directly.
4. **CODE** → Tier-1 (`maynard-Z170N-Gaming-5:8080`) handles coding/tool tasks.
5. **STRATEGY** →

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:54 PM EST.*
