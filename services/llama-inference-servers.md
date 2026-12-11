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
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF)

---

## 2. What Each Service Does

### Tier-0 — Router (`orin-nano:8085`)

A lightweight 3B-parameter model dedicated to **prompt classification**. The `router_triage.py` script sends every incoming prompt to this endpoint with a system message that asks for a single-word answer: `CHAT`, `CODE`, or `STRATEGY`. Before even calling the model, the router applies fast heuristic rules:

- **Explicit overrides**: `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 chars → STRATEGY.
- **Keyword triggers**: words like "architect", "refactor", "ansible", "systemd" force STRATEGY; tool-related words like "status", "restart", "deploy", "rag" force CODE.
- **Fallback**: if the model call times out (2.5 s) or fails, the router defaults to STRATEGY for architecture keywords, otherwise CODE.

This keeps routing latency near zero for obvious cases while still leveraging the model for ambiguous prompts.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs **Qwen2.5-Coder-14B-Instruct** (currently loaded as `qwen2.5-coder-7b` per detection) on a GTX 1080 Ti with 11 GB VRAM. This tier handles:

- Rapid coding tasks, single-file scripts, shell commands
- Tool-calling loops and log compression
- Scouting code slices and quick file operations

The systemd unit (`tune-z170n-coder.yml` playbook) configures `llama-server` with:

- `--n-gpu-layers 99` (full GPU offload)
- `--ctx-size 24576` (24K context window)
- `--parallel 1` (single concurrent request)
- `--jinja` with a custom chat template
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV-cache to save VRAM)
- `-fa on` (Flash Attention enabled)
- `Restart=always` with 5-second restart delay

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs **Qwen4-35B-A3B-UD-IQ4_XS** (a Mixture-of-Experts model with 3B active parameters) on the Jetson AGX Orin's 32 GB unified memory. This tier handles:

- Complex architecture decisions and multi-file surgery
- Root-cause diagnostics and system planning
- Ansible playbook authoring and deep code review

Configuration mirrors Tier-1: 24K context, `q8_0` KV-cache, Flash Attention, single parallel slot. The model is split across two GGUF shards (`00001-of-00002`).

### Supporting Services

- **Vision** (`agx-orin:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation — spins up only when an image is sent.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint (`/v1/audio/speech`).
- **RAG** (`agx-orin:8002`): Retrieval-Augmented Generation service backed by Qdrant.
- **Qdrant** (`agx-orin:6333`): Vector database for semantic search over wiki pages, lessons, and code.
- **Mapper** (`orin-nano:8003`): Infrastructure mapping service for node discovery and topology.

---

## 3. How It's Wired Together

### Deployment Pipeline

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository:

- `z170n.yml` — provisions Tier-1 on the GTX 1080 Ti node
- `tune-z170n-coder.yml` — tunes and restarts the coder service with updated flags
- AGX Orin playbooks manage Tier-2, Qdrant, and the RAG service

Each playbook writes a **systemd unit file** and uses a handler (`Restart llama-server`) that

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:58 AM EST.*
