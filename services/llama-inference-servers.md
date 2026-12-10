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

- **Tier-0** (`orin-nano:8085`): `qwen2.5-3b-instruct`
- **Tier-1** (`maynard-Z170N-Gaming-5:8080`): `qwen2.5-coder-7b`
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY`. The router runs on the low-power Orin Nano because it only needs to generate ≤6 tokens at temperature 0.0, making it cheap and fast.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Runs `qwen2.5-coder-7b` on a GTX 1080 Ti. Handles **CODE**-classified prompts: single-file scripts, shell commands, tool lookups, git operations, status checks, and memory/RAG searches. The 7B coder model balances speed and capability for routine coding tasks.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model, quantized to IQ4_XS across two GGUF shards) on the AGX Orin's 32 GB unified memory. Handles **STRATEGY**-classified prompts: architecture design, multi-file surgery, Ansible playbooks, root-cause diagnosis, and system planning. This is the heaviest tier and the slowest, reserved for complex reasoning.

### Triage Logic (`router_triage.py`)

The router uses a **three-stage classification pipeline**:

1. **Explicit overrides** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥601 chars → STRATEGY.
2. **Keyword heuristics** — Strategy triggers (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool triggers (`status`, `deploy`, `git`, `rag`, etc.) short-circuit before hitting the model.
3. **Model inference** — If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to the 3B model with a 2.5-second timeout. Fallback defaults to STRATEGY if strategy keywords are present, otherwise CODE.

### Supporting Services

- **RAG** (`agx-orin:8002`): `raphael-rag.service` — retrieval-augmented generation, backed by **Qdrant** (`agx-orin:6333`) vector database for semantic search over homelab documentation.
- **STT** (`orin-nano:8001`): Speech-to-text transcription endpoint.
- **TTS** (`orin-nano:8880`): Text-to-speech synthesis endpoint.
- **Mapper** (`orin-nano:8003`): Network/service mapping utility.
- **Vision** (`agx-orin:8082`): On-demand vision model (future role: `vision-inference`).

---

## 3. How It's Deployed & Wired Together

### Configuration Layer

All endpoints are defined in `config.py` with environment-variable overrides:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`
- `RAG_URL` → `http://192.168.1.128:8002`
- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`
- `MAPPER_URL` → `http://192.168.1.116:800

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:50 AM EST.*
