# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Terms like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT guard** — Prompts ≤ 4 words with no known hostnames or file extensions default to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On any exception, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) is a compact instruction that constrains the model to output exactly one word. No external libraries are used—only `json` and `urllib.request`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. Recent changes include updates to `dom_verify.py` (domain verification) and `trace_ops.py` (trace operations). These tools operate within the Kanban runner's execution context and are invoked after routing has determined the appropriate model tier.

### Guardrails

- **Prompt length cap** — Prompts ≥ 601 characters auto-escalate to STRATEGY, preventing oversized inputs from hitting smaller models.
- **Truncation** — The LLM fallback truncates input to 500 characters (`p[:500]`) to stay within context limits.
- **Timeout** — The inference call uses a 2.5-second timeout; failures fall through to the keyword-based hard fallback.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model produces a single, predictable tier word.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |
| Inference endpoint | local node | via `ROUTER_URL` |

### Ansible Playbooks

Deployment is managed through Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline on the Ubuntu compute node (`thinkpad-p53` by default). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under systemd with a dedicated system user (`nologin` shell, no home directory). The playbooks use `become: true` for privilege escalation and `become_user` for running application-level tasks as the service user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **LLM** | Large Language Model — the AI model class powering inference and text generation. |
| **Kanban** | A visual task management system; here it refers to the workflow runner that executes tool modules. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and dependencies. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **`@mention`** | A user-typed prefix (e.g., `@14b`) that overrides automatic routing and forces a specific tier. |
| **TRIAGE_SYSTEM** | The system prompt sent to the triage model instructing it to classify prompts into one of three tiers. |
| **`ROUTER_URL`** | The base URL of the local inference endpoint used for LLM-based tier classification. |
| **Guardrails** | Constraints and safety checks (timeouts, length caps, fallbacks) that prevent misrouting or runaway execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:40 PM EST.*
