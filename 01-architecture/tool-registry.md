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

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing useful, the function re-checks strategy triggers and defaults to CODE.

### Guardrails

- **No external HTTP calls** — Only `urllib.request` to the local `ROUTER_URL`. No cloud APIs.
- **Deterministic temperature** — The triage model runs at `temperature: 0.0` to eliminate randomness.
- **Timeout ceiling** — The LLM fallback has a hard 2.5-second timeout; failure falls through to keyword-based defaults.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call to bound latency and token cost.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user at `/opt/raphael-mapper` with its own Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) at `/opt/raphael-tts`.

## Deployment & Wiring

### Ports & Endpoints

- **Router triage** communicates with the local inference endpoint at `ROUTER_URL` (defined in `config.py`), hitting the `/chat/completions` path.
- **Raphael AST Mapper** listens on port **8003** on `orin-nano`.
- **Raphael TTS** deploys alongside Piper at `/opt/piper` on the target worker node.

### Systemd & Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- `deploy_mapper.yml` — Creates the `raphael` system user, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the mapper package. Runs with `become: true` on `orin-nano`.
- `deploy_raphael_tts_ubuntu.yml` — Installs system dependencies via `apt`, sets up the TTS pipeline with the `en_US-amy-medium` voice model. Targets `thinkpad-p53` by default.
- `deploy_ai_master.yml` — Handles systemd unit creation for the AI master service.

### Key Configuration Points

- The `ROUTER_URL` in `config.py` must point to a reachable OpenAI-compatible inference endpoint serving `qwen2.5-3b-instruct`.
- The `TRIAGE_SYSTEM` prompt is hardcoded in `router_triage.py` and defines the classification contract—reply with exactly one word: CHAT, CODE, or STRATEGY.
- Service users are created as system accounts with `/usr/sbin/nologin` shell and no home directory for security isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM prompt to ground responses in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format used for API payloads. |
| **HTTP** | HyperText Transfer Protocol — the protocol used for API communication between services. |
| **API** | Application Programming Interface — a defined way for software components to communicate. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuring servers via YAML playbooks. |
| **Piper** | A fast, local neural TTS engine used for voice generation in the homelab. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Guardrails** | Constraints and safety checks that prevent a system from taking unintended or unsafe actions. |
| **Triage** | The process of quickly classifying and routing incoming requests to the appropriate handler. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order until one matches. |
| **Fallback** | A default

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:25 AM EST.*
