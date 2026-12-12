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
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS` (Mixture-of-Experts, 35B total / 3B active)

---

## 2. What Each Service Does

### Tier-0 — Router (`orin-nano:8085`)

A lightweight 3B model that acts as a **traffic cop**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, prompt length, `@`-mentions). If heuristics are ambiguous, it sends the prompt to the 3B model with a system prompt that demands a single-word classification: **CHAT**, **CODE**, or **STRATEGY**.

- **CHAT** → greetings, acknowledgments, simple replies
- **CODE** → single-file scripts, tool lookups, git ops, status checks
- **STRATEGY** → architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis

The router uses `max_tokens: 6` and `temperature: 0.0` for deterministic, near-instant classification.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A **Qwen2.5-Coder-14B** model on a GTX 1080 Ti (11 GB VRAM). Deployed via the `tune-z170n-coder.yml` Ansible playbook, it handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices. Key flags:

- `--n-gpu-layers 99` (offload all layers to GPU)
- `--ctx-size 24576` (24K context window)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit in VRAM)
- `-fa on` (Flash Attention enabled)
- `--parallel 1` (single concurrent request)
- `--jinja --chat-template-file` (Jinja2 chat template for proper formatting)

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A **Qwen4-35B-A3B** (Mixture-of-Experts) model on the Jetson AGX Orin's 32 GB unified memory. This is the heaviest tier, reserved for complex architecture decisions, root-cause diagnostics, and code surgery. It runs with the same 24K context, `q8_0` KV-cache quantization, and Flash Attention as Tier-1, but leverages the MoE architecture to activate only ~3B parameters per token while maintaining 35B total capacity.

### Supporting Services

- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by **Qdrant** (`:6333`). Syncs wiki content and lessons on every commit.
- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation.
- **STT/TTS** (`orin-nano:8001/8880`): Speech-to-text and text-to-speech endpoints for voice interfaces.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service.

---

## 3. How It's Wired Together

### Request Flow

1. **Client** sends a prompt to the harness.
2. **`router_triage.py`** classifies the prompt (heuristics first, then 3B model fallback).
3. The classified tier determines which `llama-server` endpoint receives the full request via `Z170N_LLM_URL` or `ORIN_LLM_URL`.
4. The response streams back through the same OpenAI-compatible API.

### Deployment & systemd

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) managed by Ansible playbooks:

- **Tier-1**: `tune-z170n-coder.yml` template generates the unit file with `ExecStart` pointing to the GGUF model, GPU layers, context size, and KV-cache settings. A handler triggers `daemon_reload` + restart on config changes.
- **Tier-2**: Deployed similarly on `agx-orin`, with the MoE model split across two GGUF shards (`-00001-of-00002.gguf`).
- **Tier-0**: Runs on `orin-nano` with the 3B model at port `8085`.

All services use `Restart=always` / `RestartSec=5` for automatic recovery.

### Configuration

The `config.py` module centralizes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:41 AM EST.*
