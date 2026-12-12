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

A lightweight 3B-parameter model that acts as a **traffic cop**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, prompt length, explicit `@tier` mentions). If heuristics are ambiguous, it sends the prompt to the 3B model with a system instruction to classify it as **CHAT**, **CODE**, or **STRATEGY** — returning a single word in ≤6 tokens at temperature 0.0. This keeps routing latency under ~2.5 seconds.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti (11 GB VRAM). Handles **single-file scripts, shell commands, tool lookups, log compression, and scouting code slices**. The Ansible playbook (`tune-z170n-coder.yml`) configures `llama-server` with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576`
- `--parallel 1`
- `--jinja` with a custom chat template
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit VRAM)
- `-fa on` (Flash Attention enabled)
- `Restart=always` / `RestartSec=5` for self-healing

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` on the Jetson AGX Orin's 32 GB unified memory. Tackles **architecture design, multi-file surgery, Ansible playbooks, root-cause diagnosis, and system planning**. Same context size (24,576) and KV-cache quantization as Tier-1, but the larger model provides deeper reasoning.

### Supporting Services

- **RAG** (`agx-orin:8002`): Retrieval-augmented generation service that indexes wiki/docs into Qdrant vectors for semantic search.
- **Qdrant** (`agx-orin:6333`): Vector database storing embeddings for RAG lookups.
- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation for image analysis.
- **STT/TTS** (`orin-nano:8001/8880`): Speech-to-text and text-to-speech endpoints for voice interaction.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service for node discovery.

---

## 3. How It's Wired Together

### Request Flow

1. **Client** sends a prompt to the harness.
2. **`router_triage.py`** applies heuristics → falls back to Tier-0 (3B) classification.
3. Based on the tier word:
   - **CHAT** → Tier-0 (`orin-nano:8085`)
   - **CODE** → Tier-1 (`maynard-Z170N-Gaming-5:8080`)
   - **STRATEGY** → Tier-2 (`agx-orin:8080`)
4. If RAG context is needed, the harness queries `agx-orin:8002` which searches Qdrant (`:6333`).

### Deployment

All services are managed via **Ansible playbooks** in `homelab-iac/`:

- `z170n.yml` — deploys Tier-1 `llama-server` systemd unit
- `tune-z170n-coder.yml` — tunes model parameters and restarts the service
- `profile_infra.yaml` — declares defined vs. detected state for drift tracking

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) with `Restart=always`, ensuring automatic recovery. Configuration is templated via Ansible variables (`{{ model_path }}`, `{{ ctx_size }}`, `{{ bind_port }}`).

### Key Configuration (`config.py`)

Environment variables control all endpoints. Defaults point to the three nodes above. The `EXTRA_LLM_NODES` env var allows adding additional inference backends dynamically via JSON.

---

## Learning Corner: Ac

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:29 AM EST.*
