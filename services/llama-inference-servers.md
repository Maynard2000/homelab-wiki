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

A lightweight 3B-parameter model that acts as a **traffic cop**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, prompt length, `@mention` tags like `@router`, `@14b`, `@32b`). If heuristics are inconclusive, it sends the prompt to the 3B model with a system prompt asking it to classify the request as **CHAT**, **CODE**, or **STRATEGY** — returning a single word in ≤6 tokens at temperature 0.0.

- **CHAT** → greetings, simple conversational replies
- **CODE** → single-file scripts, tool lookups, git/file ops, status checks
- **STRATEGY** → architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `Qwen2.5-Coder-14B-Instruct` on a GTX 1080 Ti (11 GB VRAM). The Ansible playbook `tune-z170n-coder.yml` configures it with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit VRAM)
- `-fa on` (Flash Attention enabled)
- `--parallel 1` (single concurrent request)
- `--jinja` with a custom chat template file

This tier handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B` (a Mixture-of-Experts model with 3B active parameters) on the Jetson AGX Orin's 32 GB unified memory. Configured with 24K context, `q8_0` KV-cache, Flash Attention, and `--parallel 1`. This tier handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image analysis request arrives.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint (`/v1/audio/speech`).
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service (`raphael-rag.service`) that queries documents and feeds context to the LLM.
- **Qdrant** (`agx-orin:6333`): Vector database storing document embeddings for RAG retrieval.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service for node discovery and topology.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each inference node is provisioned through dedicated playbooks in `homelab-iac/`:

- **`z170n.yml`** — deploys the Tier-1 `llama-server` systemd unit on `maynard-Z170N-Gaming-5`
- **`tune-z170n-coder.yml`** — tunes the 1080 Ti coder server with optimized flags

The systemd unit template uses Jinja2 variables (`{{ model_path }}`, `{{ ctx_size }}`, `{{ bind_port }}`) and includes `Restart=always` with `RestartSec=5` for resilience. A handler triggers `daemon_reload` and service restart on config changes.

### Request Flow

1. **Client** sends a prompt to the harness
2. **`router_triage.py`** classifies the prompt (heuristics first, then 3B model fallback)
3. Based on the tier word, the request is routed to the appropriate backend URL:
   - `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
   - `ORIN

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:00 PM EST.*
