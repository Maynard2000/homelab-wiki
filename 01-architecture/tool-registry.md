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

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log`, and `search` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` encapsulates a discrete capability:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning & design |
| `contract_ops.py` | Contract validation & mapping |

The `architect_ops.py` and `contract_ops.py` modules are the most recently modified, reflecting active development on the architecture planning and web contract mapping pipelines.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies. The service runs as the `raphael` user with no shell access.

### Raphael TTS Server & Pipeline

Deployed on `thinkpad-p53` (configurable via `target_worker`) via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System user | `maynard` (default) |

System dependencies installed via `apt`: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The TTS pipeline uses Piper with an ONNX voice model downloaded from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the core AI master process, ensuring it starts on boot and restarts on failure.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Router Triage (inference) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **RAG** — Retrieval-Augmented Generation. A technique where external knowledge is fetched and injected into the prompt context before the LLM generates a response.
- **[TTS](/glossary#tts)** — Text-to-Speech. Converting written text into spoken audio, used here via the Piper [ONNX](/glossary#onnx) engine.
- **[AST](/glossary#ast)** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the mapper for code analysis.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models, enabling cross-platform inference.
- **LLM** — Large Language Model. A neural network trained on massive text corpora to generate and understand language.
- **Systemd** — The init system and service manager on Linux. Controls how daemons start, stop, and restart.
- **Ansible** — An automation tool for configuring and deploying software across servers using YAML playbooks.
- **[Kanban](/glossary#kanban)** — A workflow management method using visual boards (columns like "To Do," "In Progress," "Done") to track tasks.
- **Idempotency** — The property of an operation that can be applied multiple times without changing the result beyond the initial application.
- **`@mention` routing** — A convention where prefixing a prompt with `@modelname` (e.g., `@3b`, `@14b`) forces a specific routing tier, bypassing keyword analysis.
- **Guardrails** — Constraints and validation rules that prevent AI agents from executing unauthorized or dangerous operations.
- **Tier** — A classification level (CHAT, CODE, STRATEGY) that determines which model and toolchain handles a request.

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:35 AM EST.*
