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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `wiki`, `rag`, `log` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On any exception or unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Key Configuration Values

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for local inference endpoint |
| `TRIAGE_SYSTEM` | Hardcoded in `router_triage.py` | System prompt for LLM fallback classifier |
| `max_tokens: 6` | Hardcoded | Limits LLM response to a single tier word |

### Known Hostnames & File Extensions

The triage logic recognizes these infrastructure targets: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also signal CODE-tier intent.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across multiple nodes using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |
| AI Master | (via `deploy_ai_master.yml`) | — | systemd-managed |

### Raphael AST Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` with `become: true`. Creates a system user `raphael` (nologin shell, no home), sets up `/opt/raphael-mapper` with a Python venv, and installs mapper dependencies. The service listens on **port 8003**.

### Raphael TTS (`deploy_raphael_tts_ubuntu.yml`)

Targets a configurable worker node (`target_worker` variable, defaults to `thinkpad-p53`). Installs system dependencies via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. Downloads the Piper voice model `en_US-amy-medium` (ONNX format) from HuggingFace into `/opt/piper`. The TTS pipeline lives at `/opt/raphael-tts`.

### AI Master (`deploy_ai_master.yml`)

Deploys the AI Master service as a **systemd unit**, ensuring it starts on boot and restarts on failure. The playbook copies the unit file to the appropriate systemd directory.

### Port & Network Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | via `ROUTER_URL` | HTTP (local) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM context before generation, improving factual accuracy. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy responses. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **systemd** | The init system and service manager on Linux; manages daemon lifecycle (start, stop, restart, boot-time activation). |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Ansible playbook** | A YAML file defining automated tasks to configure and deploy software across remote hosts. |
| **`become: true`** | Ansible directive meaning "run tasks with elevated (sudo) privileges." |
| **Piper** | A fast, local neural TTS system optimized for edge deployment. |
| **`ROUTER_URL`** | Configuration variable pointing to the local inference API endpoint used by the triage classifier. |
| **Tier** | A routing classification (CHAT, CODE, STRATEGY) determining which model and toolchain handles a request. |
| **Waterfall** | A sequential decision pattern where each rule is checked in order; the first match wins. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:59 AM EST.*
