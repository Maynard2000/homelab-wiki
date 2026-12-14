# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. A prompt ≥ 601 characters also auto-escalates to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, or `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `restart`, `service`, `gpu`, etc. route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Key Configuration Values

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for local inference endpoint |
| `TRIAGE_SYSTEM` | Hardcoded in `router_triage.py` | System prompt for LLM fallback classifier |
| `max_tokens: 6` | Hardcoded | Limits LLM response to a single tier word |
| `timeout=2.5` | Hardcoded | Max seconds before fallback logic kicks in |

### Known Host Targets

The triage logic references these homelab hosts as CODE-tier signals: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael Mapper Service (`deploy_mapper.yml`)

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

Tasks include creating the system user, install directory, Python [venv](/glossary#venv), and installing mapper dependencies.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys the Text-to-Speech pipeline on a Ubuntu compute node:

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default) |
| User | `maynard` (default) |
| TTS dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.

### AI Master Deployment (`deploy_ai_master.yml`)

Handles [systemd](/glossary#systemd) unit creation for the AI master service, copying unit files to the appropriate systemd path.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (Router) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before generation. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and reason about language. |
| **RAG Index** | A searchable vector database of document chunks used to retrieve relevant context for prompts. |
| **Systemd** | The init system and service manager on Linux; manages daemons, their startup, and lifecycle. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Ansible Playbook** | A YAML file defining automation tasks to configure or deploy software on target hosts. |
| **Tier (CHAT/CODE/STRATEGY)** | Routing classification levels: CHAT for casual conversation, CODE for tool/script tasks, STRATEGY for complex multi-step planning. |
| **`@mention`** | An explicit user override in the prompt (e.g., `@32b`) that forces routing to a specific tier regardless of content analysis. |
| **Piper** | A fast, local neural TTS engine used here with the `en_US-amy-medium` voice model. |
| **`ROUTER_URL`** | The base HTTP endpoint of the local inference server that the triage classifier calls as a fallback. |
| **Waterfall** | A sequential decision pattern where each check is tried in order; the first match wins. |
| **`temperature: 0.0`** | An LLM parameter meaning fully deterministic output — no randomness, ideal for classification tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:35 AM EST.*
