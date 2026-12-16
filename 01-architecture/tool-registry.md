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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters force STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Local model fallback** — For anything ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the model call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. The `trace_ops.py` module (recently updated) handles trace retrieval and analysis. Other modules cover the full operational surface: file CRUD, git workflows, root-cause analysis, domain verification, replay gating, state locking, architect-level planning, and contract enforcement.

### Key Configuration

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage timeout | 2.5 seconds | Hard cap on model call |
| `max_tokens` | 6 | Minimal response for tier word |
| `temperature` | 0.0 | Deterministic classification |

## Deployment & Wiring

### Service Deployment

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper | 8003 |
| `thinkpad-p53` | raphael-tts | varies |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) deploys to `orin-nano` under `/opt/raphael-mapper`, running as a dedicated system user `raphael` with `/usr/sbin/nologin` shell. It creates a Python virtual environment and installs mapper dependencies. The service listens on port **8003**.

The **Raphael TTS Server & Pipeline** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker` variable) under `/opt/raphael-tts`. It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The pipeline uses the Piper TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face.

### Systemd Integration

Services are managed via systemd units deployed through Ansible's `ansible.builtin.copy` module. The `deploy_ai_master.yml` playbook handles the master AI service unit file placement. Each service runs under its dedicated system user with appropriate directory ownership (`0755` mode on install directories).

### Playbook Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `thinkpad-p53` | TTS deploy target |
| `service_user` | `raphael` | Mapper service user |
| `install_dir` | `/opt/raphael-mapper` | Mapper install path |
| `service_port` | `8003` | Mapper listen port |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **CRUD** | Create, Read, Update, Delete — basic data operations |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **TTL** | Time To Live — how long a cached or transient value remains valid |
| **RCA** | Root Cause Analysis — systematic process for identifying fault origins |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **Kanban** | A visual workflow management method using cards and boards to track work items |
| **Guardrails** | Constraints and rules that prevent an AI system from taking unauthorized or unsafe actions |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Systemd** | The init system and service manager on modern Linux distributions |
| **Ansible** | An automation tool for configuring and deploying software across multiple hosts |
| **Piper** | A fast, local neural TTS system optimized for edge deployment |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:00 PM EST.*
