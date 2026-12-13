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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, strategy triggers are re-checked; otherwise the default is CODE.

### Guardrails

- **Deterministic overrides first** — `@mention` tags and keyword lists are evaluated before any model call, ensuring predictable routing for common patterns.
- **Timeout cap** — The LLM fallback uses a 2.5-second timeout; failure falls through to a safe default rather than blocking.
- **Prompt truncation** — Only the first 500 characters are sent to the triage model, bounding inference cost.
- **Single-word output** — The triage system prompt instructs the model to reply with exactly one word, minimizing token usage and parsing ambiguity.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper (AST/Web Contract) | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |
| AI Master (inference) | per `deploy_ai_master.yml` | systemd-managed |

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Deploys AST Repo & Web Contract Mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | TTS server with Piper voice model |
| `deploy_ai_master.yml` | worker node | AI inference master + systemd unit |

### Key Deployment Details

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home).
- **Install directory**: `/opt/raphael-mapper` (mapper) or `/opt/raphael-tts` (TTS).
- **Python venv**: Created at `<install_dir>/venv` under the service user.
- **TTS dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from HuggingFace).
- **Systemd**: `deploy_ai_master.yml` installs a systemd unit for the inference master service.

### Router URL Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint's `/chat/completions` path, following an OpenAI-compatible API format.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before generation. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **systemd** | The init system and service manager on Linux; manages daemons, their startup order, and restart policies. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **triage** | The process of quickly assessing and routing an item (here, a prompt) to the correct handler based on priority or type. |
| **waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **guardrail** | A constraint or safety rule that prevents misrouting, runaway costs, or unsafe behavior in automated systems. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate provisioning or deployment on target hosts. |
| **Piper** | A fast, local neural TTS system optimized for edge devices, used here for voice generation. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:46 AM EST.*
