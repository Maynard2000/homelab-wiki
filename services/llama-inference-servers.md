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
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS` (Mixture-of-Experts, 2-shard GGUF)

---

## 2. What Each Service Does

### Tier-0 — Router (`orin-nano:8085`)

A lightweight 3B parameter model that acts as a **traffic cop**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, prompt length, `@`-mentions), then falls back to a single-shot LLM call asking the 3B model to classify the prompt into one of three tiers:

- **CHAT** → greetings, simple replies, no tools needed
- **CODE** → single-file scripts, shell commands, tool lookups, status checks
- **STRATEGY** → architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis

The router returns in ≤2.5 seconds with a 6-token budget and temperature 0.0, keeping it deterministic and fast.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `Qwen2.5-Coder-14B-Instruct` (detected alias: `qwen2.5-coder-7b`) on a GTX 1080 Ti with 11 GB VRAM. Configured via the `tune-z170n-coder.yml` Ansible playbook with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit VRAM)
- `--parallel 1` (single concurrent request)
- `--jinja` + `--chat-template-file` (structured tool-calling)
- `-fa on` (Flash Attention enabled)

This tier handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` — a 35B-parameter Mixture-of-Experts model with only 3B active parameters per token — on the Jetson AGX Orin's 32 GB unified memory. Same context and cache settings as Tier-1. This tier handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image is analyzed.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint.
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint.
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by Qdrant.
- **Qdrant** (`agx-orin:6333`): Vector database storing embeddings for semantic search.
- **Mapper** (`orin-nano:8003`): Network/service discovery mapper.

---

## 3. How It's Deployed & Wired Together

### Deployment via Ansible

Each tier is managed by a dedicated Ansible playbook in `homelab-iac/playbooks/`:

- `z170n.yml` — deploys Tier-1 on the GTX 1080 Ti node
- `tune-z170n-coder.yml` — configures model parameters and systemd unit
- AGX Orin services are managed via their own playbooks

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) with `Restart=always` and `RestartSec=5`, ensuring automatic recovery from crashes.

### Request Flow

1. **Client** sends a prompt to the harness
2. **`router_triage.py`** applies heuristics → falls back to Tier-0 (3B) classification
3. Based on the tier word returned, the request is forwarded to:
   - **CHAT** → Tier-0 (`orin-nano:8085`)
   - **CODE** → Tier-1 (`maynard-Z170N-Gaming-5:8080`)
   - **STRATEGY** → Tier-2 (`agx-orin:8080`)
4. If the prompt involves knowledge retrieval, the **RAG service** (`agx-orin:8002`) queries

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:04 PM EST.*
