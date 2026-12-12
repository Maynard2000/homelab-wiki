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

A lightweight 3B-parameter model that performs **prompt triage**. The `router_triage.py` script first applies fast heuristic rules (keyword triggers, explicit `@mentions`, prompt length ≥ 601 chars). If heuristics are inconclusive, it sends the prompt to the 3B model with a system instruction to classify it as exactly one of:

- **CHAT** — greetings, simple conversational replies, no tools needed.
- **CODE** — single-file scripts, shell commands, tool lookups, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis.

The router model runs with `max_tokens: 6` and `temperature: 0.0` for deterministic single-word output.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A **Qwen2.5-Coder-14B** model served via `llama-server` on a GTX 1080 Ti (11 GB VRAM). This tier handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices. Key configuration from the Ansible playbook (`tune-z170n-coder.yml`):

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--parallel 1` (single concurrent request)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to fit VRAM)
- `-fa on` (Flash Attention enabled)
- `--jinja --chat-template-file` (Jinja2 chat template for proper formatting)
- `--alias qwen2.5-coder-14b`

The systemd unit uses `Restart=always` with `RestartSec=5` for resilience.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

A **Qwen4-35B-A3B** (Mixture-of-Experts, 3B active parameters) model running on the Jetson AGX Orin's 32 GB unified memory. This tier handles complex architecture decisions, root-cause diagnostics, and code surgery. Configuration mirrors Tier-1: 24K context, `q8_0` KV-cache, Flash Attention, `--parallel 1`.

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when image analysis is requested.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint (`/v1/audio/speech`).
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by Qdrant.
- **Qdrant** (`agx-orin:6333`): Vector database for semantic search over wiki/docs.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

Each inference backend is deployed through dedicated Ansible playbooks:

- **`tune-z170n-coder.yml`** — Configures the Tier-1 `llama-server` systemd unit on `maynard-Z170N-Gaming-5`. Manages the unit file, model path, and triggers a `daemon_reload` + restart via handler.
- **`z170n.yml`** — Broader Z170N provisioning including llama-server port and GPU layer configuration.

The `profile_infra.yaml` tracks **defined vs. detected** state for each node, enabling drift detection. All three inference nodes show `drift: none`, meaning declared intent matches running reality.

### Request Flow

1. **Client** sends a prompt to the harness.
2. **`router_triage.py`** classifies the prompt (heuristics first, then 3B model fallback).
3. Based on the tier word (`CHAT`, `CODE`, `STRATEGY`), the request is routed to the appropriate backend URL:
   - `CHAT

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:14 AM EST.*
