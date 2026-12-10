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

## 2. What Each Service Does (Plain English)

### Tier-0 — Router (`orin-nano:8085`)

The **front door**. A small 3B-parameter model (`qwen2.5-3b-instruct`) that classifies every incoming prompt into one of three buckets:

- **CHAT** — greetings, simple conversational replies, no tools needed.
- **CODE** — single-file scripts, shell commands, status checks, git/file operations.
- **STRATEGY** — architecture decisions, multi-file surgery, Ansible playbooks, root-cause diagnosis.

The `router_triage.py` script first applies **fast heuristic rules** (keyword triggers, prompt length ≥ 601 chars, explicit `@router`/`@tactician`/`@strategist` tags). If heuristics are inconclusive, it sends the prompt to the 3B model with a 2.5-second timeout and asks for a single-word classification. On failure, it falls back to keyword matching.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

Handles **CODE-tier** requests. Runs `qwen2.5-coder-7b` on a GTX 1080 Ti — fast enough for interactive coding tasks, tool lookups, and operational commands. This is the workhorse for day-to-day automation and file operations.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

Handles **STRATEGY-tier** requests. Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model quantized to IQ4_XS) on the Jetson AGX Orin's 32 GB unified memory. Reserved for complex reasoning: architecture design, multi-file refactoring, system diagnosis, and Ansible playbook authoring.

### Supporting Services

- **RAG** (`agx-orin:8002`) — retrieval-augmented generation service that feeds context from indexed documents into prompts.
- **Qdrant** (`agx-orin:6333`) — vector database backing the RAG pipeline for semantic search.
- **STT** (`orin-nano:8001`) — speech-to-text transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** (`orin-nano:8880`) — text-to-speech synthesis endpoint (`/v1/audio/speech`).
- **Vision** (`agx-orin:8082`) — on-demand vision model for image analysis (`/v1/chat/completions`).
- **Mapper** (`orin-nano:8003`) — network/host mapping utility.

---

## 3. How It's Deployed & Wired Together

### Systemd Units & State

Each inference node runs `llama-server` as a **systemd service** (unit name `llama-server.service`, state: `enabled`). Supporting services on `agx-orin` include:

- `qdrant.service` (port `6333`, enabled)
- `raphael-rag.service` (port `8002`, enabled)

All services are detected as **running** with **zero drift** between defined intent and observed reality (per `profile_infra.yaml`).

### Configuration Flow

The `config.py` module centralizes all endpoint URLs via environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`
- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`
- `RAG_URL` → `http://192.168.1.128:8002`
- `MAPPER_URL` → `http://192.1

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:29 AM EST.*
