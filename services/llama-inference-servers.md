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
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS` (Mixture-of-Experts, 2-part GGUF)

---

## 2. What Each Service Does

### Tier-0 — Router (`orin-nano:8085`)

A lightweight 3B model that performs **intent classification only**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, prompt length, `@`-mentions). If heuristics are ambiguous, it sends the prompt to the 3B model with a system prompt that demands a single-word answer: `CHAT`, `CODE`, or `STRATEGY`. The result is capped at `max_tokens: 6` with `temperature: 0.0` for deterministic routing.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A coding-focused 7B model on a dedicated GPU. Handles single-file scripts, shell commands, tool lookups, log compression, and scouting code slices. Deployed via the Ansible playbook `tune-z170n-coder.yml` with these key flags:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576`
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to save VRAM)
- `-fa on` (Flash Attention enabled)
- `--parallel 1` (single concurrent request)
- `--jinja` with a custom chat template file

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A large 35B Mixture-of-Experts model running on the AGX Orin's 32 GB unified memory. Handles complex architecture decisions, root-cause diagnostics, multi-file code surgery, and Ansible playbook authoring. Also runs `24,576` context with `q8_0` KV-cache and Flash Attention.

### Supporting Services

- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by **Qdrant** (`:6333`). Recent commits added incremental sync (`sync_rag`) that sends deleted document paths and includes OtterWiki content on every commit.
- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — starts only when a request arrives.
- **STT/TTS** (`orin-nano:8001/8880`): Speech-to-text and text-to-speech endpoints for voice interaction.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service.

---

## 3. How It's Wired Together

### Request Flow

1. A prompt arrives at the harness, which calls `classify_tier()` in `router_triage.py`.
2. **Heuristic pass**: checks for `@`-mentions, keyword triggers (`architect`, `refactor`, `systemd` → STRATEGY; `hardware`, `deploy`, `git` → CODE), and prompt length (≥601 chars → STRATEGY).
3. **Model pass** (if heuristics inconclusive): sends the first 500 chars to `orin-nano:8085` with a 2.5-second timeout.
4. **Fallback**: if the router is unreachable, defaults to STRATEGY if strategy keywords exist, otherwise CODE.
5. The harness dispatches to the appropriate tier's `/v1/chat/completions` endpoint using URLs from `config.py` (`Z170N_LLM_URL`, `ORIN_LLM_URL`, `ROUTER_URL`).

### Deployment & systemd

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) managed by Ansible playbooks:

- `tune-z170n-coder.yml` deploys Tier-1 on the Z170N with a handler that triggers `daemon_reload` + restart on config changes.
- The AGX Orin runs `llama-server.service`, `raphael-rag.service`, and `qdrant.service`, all enabled at boot.
- Vision uses **socket activation** — the systemd socket listens on `:8082` and spawns the model process only on first request, saving memory.

### Configuration

All endpoints are centralized in `config.py` with environment variable overrides. The `profile_infra.yaml` file tracks **defined vs. detected** state for each node, enabling drift detection between intended and actual service configurations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:45 PM EST.*
