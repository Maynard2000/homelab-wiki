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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, `log`, and `inventory` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a strict system prompt demanding a single-word tier response. Timeout is 2.5 s.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; if found, returns STRATEGY, otherwise defaults to CODE.

### Guardrails

- **Prompt truncation** — Only the first 500 characters of the prompt are sent to the triage LLM, bounding token cost.
- **Deterministic temperature** — The triage call uses `temperature: 0.0` and `max_tokens: 6` to ensure reproducible, single-word classifications.
- **No external dependencies** — Only `urllib.request` and `json` from the standard library are used, eliminating pip-install risk on edge nodes.
- **Graceful degradation** — Any exception during the LLM fallback is silently caught; the function never crashes the pipeline.

### Key Configuration Values

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Lightweight classifier |
| Timeout | 2.5 seconds | Max triage latency |
| Max tokens | 6 | Single-word output cap |

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | raphael-tts | — |
| `deploy_ai_master.yml` | AI master node | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Virtual environment**: Python 3 venv at `/opt/raphael-mapper/venv`
- **Service port**: `8003`
- **Tasks**: Creates system user, install directory, venv, and installs Python dependencies.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS (Text-to-Speech) Server & Pipeline:

- **Target**: `thinkpad-p53` (configurable via `target_worker` variable)
- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI master service with a systemd unit file copied to the target node. This is the primary inference orchestrator that the router triage ultimately dispatches to.

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd path, ensuring services start on boot and can be monitored via `systemctl status`.

### Network Wiring

- The router triage module communicates with the inference endpoint via HTTP POST to `{ROUTER_URL}/chat/completions` using an OpenAI-compatible API format.
- The mapper service listens on port **8003** on `orin-nano`.
- All inter-service communication stays within the local network—no external API calls are made during triage or execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **LLM** | Large Language Model — AI model capable of generating and understanding text |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents into an LLM's context |
| **TTS** | Text-to-Speech — technology converting written text into spoken audio |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts |
| **systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Ansible** | Automation tool for configuring and deploying software across multiple machines |
| **CHAT tier** | Routing tier for simple conversational prompts handled by a lightweight model |
| **CODE tier** | Routing tier for tool lookups, scripts, and operational commands |
| **STRATEGY tier** | Routing tier for complex architecture, multi-file, and planning tasks |
| **triage** | The process of classifying and routing an incoming request to the right handler |
| **waterfall** | A sequential series of checks where the first match wins

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:14 AM EST.*
