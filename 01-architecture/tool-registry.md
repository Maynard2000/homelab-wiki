# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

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

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/code keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — For anything still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing useful, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner` tool suite provides the execution layer:

- **`file_ops.py`** — Read, write, and manipulate files on target nodes.
- **`git_ops.py`** — Clone, pull, commit, and push operations against the homelab's Git repositories.
- **`state_lock.py`** — Prevents concurrent tool invocations from conflicting by enforcing a lock on shared state.

### Deployment Targets

The registry and its associated services deploy across multiple homelab nodes:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | — |
| Various workers | AI Master systemd services | — |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Service port:** `8003`
- **Runtime:** Python virtual environment created at `/opt/raphael-mapper/venv`
- **Playbook:** `homelab-iac/deploy_mapper.yml`

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python venv, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to Ubuntu compute nodes (default: `thinkpad-p53`):

- **Install directory:** `/opt/raphael-tts`
- **Piper directory:** `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Playbook:** `homelab-iac/playbooks/deploy_raphael_tts_ubuntu.yml`

### AI Master Service

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the AI Master process, ensuring the router and downstream toolchain start on boot and restart cleanly on failure.

### Router Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint. The triage module communicates exclusively via HTTP POST to `{ROUTER_URL}/chat/completions`, keeping the dependency surface minimal—only `json` and `urllib.request` from the standard library.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplements LLM responses with retrieved documents or knowledge base hits. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its dependencies, preventing conflicts between projects. |
| **systemd** | The default init system and service manager on most Linux distributions; manages daemon processes, boot-time startup, and restart policies. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and deploy software across remote hosts over SSH. |
| **Kanban** | A visual workflow management method; here it refers to the task-queue system that tracks and dispatches AI agent work items. |
| **`@mention`** | A user-typed prefix (e.g., `@32b`) in a prompt that explicitly overrides automatic tier classification and forces routing to a specific model tier. |
| **Triage** | The process of quickly assessing and categorizing an incoming request to determine the appropriate handling path—in this case, assigning a prompt to CHAT, CODE, or STRATEGY. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins and subsequent checks are skipped. |
| **`temperature: 0.0`** | An LLM parameter that eliminates randomness, making the model's output deterministic and reproducible—critical for classification tasks. |
| **`max_tokens`** | A limit on the number of tokens (word-pieces) the model may generate in its response; set to

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:30 AM EST.*
