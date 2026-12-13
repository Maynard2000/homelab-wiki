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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, and `log` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `TRIAGE_SYSTEM` | System prompt | Instructs the 3B model to reply with exactly one tier word |
| `ROUTER_URL` | From `config.py` | Local inference endpoint for fallback classification |
| Timeout | 2.5 s | Hard cap on LLM fallback latency |
| `max_tokens` | 6 | Limits fallback response to a single word |

### Deployed Service Components

The registry's surrounding infrastructure is deployed via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael Mapper (AST/Web) | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS (Piper) | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Ansible Playbooks

Three primary playbooks govern deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and installs the AST/Web Contract Mapper as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the Piper voice model (`en_US-amy-medium`) from HuggingFace, and sets up the TTS pipeline under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied into place.

### Port & Network Map

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Mapper | 8003 | HTTP |
| Inference (Router fallback) | Per `ROUTER_URL` | HTTP/JSON |

### Systemd Integration

All deployed services run as systemd units under a dedicated `raphael` system user. The mapper playbook ensures the user exists with `shell: /usr/sbin/nologin` and `create_home: false`, following least-privilege conventions. Service files are placed via `ansible.builtin.copy` into the standard systemd path.

### Operational Notes

- The router triage module has **zero external Python dependencies**—only `json` and `urllib.request` from the standard library—making it trivially portable across nodes.
- The `config.py` module is the single source of truth for `ROUTER_URL`; changing the inference endpoint requires only a one-line edit.
- TTS deployment uses base64-encoded URLs for voice model downloads, keeping the playbook self-contained without hardcoded external links.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into a prompt to ground the model's response in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy responses. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **Waterfall** | A sequential decision pattern where each check is tried in order until one matches. |
| **Guardrail** | A constraint or rule that prevents a system from taking an unintended action or routing incorrectly. |
| **Triage** | Rapidly classifying an incoming request to determine its priority and appropriate handler. |
| **Ansible Playbook** | A YAML file defining automated tasks for configuring and deploying software across servers. |
| **`@mention`** | An explicit user override (e.g., `@32b`) that bypasses automatic classification and forces a specific tier. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:06 AM EST.*
