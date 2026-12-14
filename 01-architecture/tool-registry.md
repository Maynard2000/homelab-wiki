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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers and defaults to CODE.

### Guardrails

- **Token cap** — `max_tokens: 6` on the triage call prevents runaway generation.
- **Timeout** — 2.5-second hard timeout on the inference call.
- **Deterministic temperature** — `temperature: 0.0` ensures reproducible classifications.
- **No external deps** — Only `urllib.request` and `json` from the standard library; no pip installs needed.
- **Graceful degradation** — Exceptions in the LLM fallback path silently fall through to the keyword-based default.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS (Piper) | `thinkpad-p53` | — |
| AI Master | (systemd unit) | — |

## Deployment & Wiring

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper pipeline to a configurable worker (default: `thinkpad-p53`). Installs system deps (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` voice model via base64-encoded HuggingFace URLs, and sets up `/opt/raphael-tts` and `/opt/piper`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Port & Service Map

| Component | Port | Protocol |
|-----------|------|----------|
| AST Mapper | 8003 | HTTP |
| Router Triage | (via `ROUTER_URL`) | HTTP |

### Systemd Integration

Services are managed as systemd units. The AI Master playbook copies a unit file to the appropriate systemd path. The AST Mapper runs under the `raphael` system user with `/usr/sbin/nologin` shell and no home directory, following least-privilege conventions.

### Key Configuration Variables

| Variable | Purpose |
|----------|---------|
| `ROUTER_URL` | Inference endpoint for triage LLM call |
| `service_port` | 8003 (AST Mapper) |
| `install_dir` | `/opt/raphael-mapper` |
| `voice_model` | `en_US-amy-medium` (TTS) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before generation. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine used here with the Amy voice model. |
| **LLM** | Large Language Model — the AI model performing inference (e.g., qwen2.5-3b-instruct). |
| **systemd** | The init system and service manager on Linux; manages daemon lifecycle. |
| **venv** | Python virtual environment — an isolated directory for Python packages. |
| **triage** | Rapid classification of an incoming request to determine routing priority. |
| **guardrail** | A constraint or safety check that prevents misrouting or runaway behavior. |
| **Ansible playbook** | A YAML file defining automated deployment tasks for remote hosts. |
| **`@mention`** | An explicit user override (e.g., `@32b`) that bypasses automatic classification. |
| **waterfall** | A sequential series of checks where the first match wins. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:42 AM EST.*
