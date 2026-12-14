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
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On any exception or unparseable response, the function defaults to STRATEGY if strategy keywords are present, otherwise CODE.

### Key Configuration Values

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Fast classification |
| Timeout | 2.5 seconds | Keeps latency low |
| Max tokens | 6 | Single-word reply only |
| Temperature | 0.0 | Deterministic output |

### Known Host Targets

The triage recognizes these hostnames/aliases when deciding CHAT vs. CODE: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also count as known targets.

## Deployment & Wiring

### Raphael Mapper Service (`orin-nano`)

The AST Repo & Web Contract Mapper deploys via `deploy_mapper.yml` to `orin-nano`:

| Item | Detail |
|------|--------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| User | `raphael` (system, nologin) |

The playbook creates a system user, sets up a Python venv, and installs mapper dependencies.

### Raphael TTS Server (`thinkpad-p53`)

The TTS pipeline deploys via `deploy_raphael_tts_ubuntu.yml`:

| Item | Detail |
|------|--------|
| Host | `thinkpad-p53` (default worker) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies include `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `curl`. The voice ONNX model and JSON config are pulled from HuggingFace.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, ensuring the inference endpoint that `router_triage.py` calls is running as a managed service.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (router) | ai-master | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy responses. |
| **Systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **Venv** | Python virtual environment — an isolated directory holding a Python interpreter and packages, preventing dependency conflicts. |
| **Triage** | The act of quickly classifying or sorting incoming requests to determine priority and routing. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **`@mention`** | A user-typed prefix (e.g., `@32b`) that overrides automatic routing and forces a specific tier or model. |
| **Ansible Playbook** | A YAML file defining automated tasks for server configuration and deployment. |
| **Guardrails** | Rules and constraints that prevent the system from routing requests incorrectly or executing unsafe operations. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:17 AM EST.*
