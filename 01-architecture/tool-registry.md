# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer that controls how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring that every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG (Retrieval-Augmented Generation) indexing, and tool discovery. These modules feed context back into the routing pipeline so that tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict priority cascade:

1. **Explicit mentions** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥601 characters force STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` immediately escalate to STRATEGY.
3. **Short-prompt heuristic** — Prompts of ≤4 words with no known target host or file extension default to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `status`, `deploy`, `rag`, `wiki`, `restart`, `service`, `gpu` route to CODE.
5. **Model fallback** — If all heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the configured `ROUTER_URL` with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — On timeout or exception, strategy triggers are re-checked; otherwise CODE is the default.

### Tool Registry Modules

The `lab-runner/tools/` package contains the following key modules:

| Module | Role |
|--------|------|
| `_wiki_architect.py` | Generates wiki page structure from canonical sources |
| `_wiki_planner.py` | Plans page content, identifies stale sections |
| `curate_wiki.py` | Orchestrates wiki updates, removes outdated entries |
| `sync_rag.py` | Synchronizes canonical files into the RAG vector store |
| `rag_search.py` | Queries the RAG index for relevant knowledge hits |
| `find_tool.py` | Discovers and validates available tools for execution |
| `__init__.py` | Package initialization and tool registration |

### Guardrails

The registry enforces several guardrails:

- **Deterministic routing** — Temperature 0.0 on the fallback model ensures reproducible classifications.
- **Timeout protection** — The triage HTTP call has a hard 2.5-second timeout, preventing pipeline stalls.
- **Graceful degradation** — If the model endpoint is unreachable, the system falls back to keyword-based classification rather than failing.
- **Prompt truncation** — User input is capped at 500 characters for the model call, preventing token overflow.

## Deployment & Wiring

### Service Deployment

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Service | Host | Port | Install Path |
|---------|------|------|--------------|
| Raphael Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Key Playbooks

- **`deploy_mapper.yml`** — Deploys the AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up a Python venv at `/opt/raphael-mapper/venv`, and installs mapper dependencies. Runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker (default: `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Downloads the Piper voice model `en_US-amy-medium` from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file for process management.

### Router Configuration

The router triage module reads its endpoint from `config.ROUTER_URL`, which should point to the local inference server (e.g., an Ollama or vLLM instance serving `qwen2.5-3b-instruct`). The connection uses standard OpenAI-compatible `/chat/completions` API format.

### Systemd Integration

Services deploy as systemd units managed by Ansible's `ansible.builtin.copy` module, ensuring automatic restart on failure and boot-time activation. The TTS service runs under the deploying user's context (default: `maynard`), while the Mapper runs under a dedicated system user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in factual data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like RAG, AST, TTS. |
| **CHAT tier** | The simplest routing tier for conversational exchanges requiring no tools or planning. |
| **CODE tier** | Mid-complexity tier for single-file operations, tool lookups, and status checks. |
| **STRATEGY tier** | Highest complexity tier for multi-file surgery, architecture decisions, and system-level planning. |
| **Guardrails** | Safety constraints that prevent misrouting, timeout hangs, or token overflow in the AI pipeline. |
| **Piper** | A fast, local neural TTS engine used for voice synthesis in the homelab. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages daemon lifecycle, restarts, and boot ordering. |
| **Ansible playbook** | A YAML file defining automated deployment tasks executed over SSH against target hosts. |
| **Ollama** | A local LLM inference server that exposes an OpenAI-compatible API for running models on-premises. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:07 PM EST.*
