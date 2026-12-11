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

A lightweight 3B-parameter model that performs **intent classification only**. It receives the first ~500 characters of a user prompt and returns a single word: `CHAT`, `CODE`, or `STRATEGY`. It never generates a user-facing response. The router is the front door — it decides which tier handles the real work.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A 7B coder model on a dedicated GTX 1080 Ti (11 GB VRAM). Handles single-file scripts, shell commands, tool lookups, memory/history search, status checks, and git/file operations. The Ansible playbook (`tune-z170n-coder.yml`) configures it with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576`
- `--cache-type-k q8_0` / `--cache-type-v q8_0` (quantized KV-cache to save VRAM)
- `-fa on` (Flash Attention enabled)
- `--parallel 1` (single concurrent request)
- `--jinja` with a custom chat template file
- `Restart=always` / `RestartSec=5` for automatic recovery

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A 35B MoE model (`Qwen4-35B-A3B`) on the Jetson AGX Orin's 32 GB unified memory. Handles complex architecture, root-cause diagnostics, multi-file surgery, Ansible playbooks, and system planning. Also runs:

- **Vision** (`:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation
- **RAG** (`:8002`): `raphael-rag.service` — retrieval-augmented generation pipeline
- **Qdrant** (`:6333`): Vector database for semantic search over wiki/docs

### Supporting Services

- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint (`/v1/audio/transcriptions`)
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis (`/v1/audio/speech`)
- **Mapper** (`orin-nano:8003`): Infrastructure topology mapper

---

## 3. How It's Wired Together

### Request Routing Flow

1. A prompt arrives at `router_triage.py`.
2. **Fast-path heuristics** run first (no LLM call):
   - Explicit mentions like `@router`, `@14b`, `@32b` force a tier.
   - Prompts ≥ 601 characters auto-escalate to STRATEGY.
   - Keyword triggers (`architect`, `refactor`, `systemd`, etc.) → STRATEGY.
   - Short prompts (≤ 4 words) with no known targets → CHAT.
   - Tool-related keywords (`status`, `deploy`, `git`, `rag`) → CODE.
3. If heuristics are inconclusive, the prompt is sent to the **Tier-0 3B model** on `orin-nano:8085` with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
4. The returned tier word selects the backend URL:
   - `CHAT` → Tier-0 (or local quick reply)
   - `CODE` → `Z170N_LLM_URL` (`http://192.168.1.103:8080/v1`)
   - `STRATEGY` → `ORIN_LLM_URL` (`http://192.168.1.128:8080/v1`)

### Deployment & systemd

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) managed by Ansible playbooks:

- `playbooks/z170n.yml` deploys Tier-1 on `maynard-Z170N-Gaming-5`
- `playbooks/tune-z170n-coder.yml` tunes model parameters and restarts the service
- AGX Orin services (`llama-server`, `raphael-rag`, `qdrant`) are enabled at boot

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:42 AM EST.*
