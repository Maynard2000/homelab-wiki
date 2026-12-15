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

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤ 4 words with no known target identifiers (hostnames, file extensions) default to CHAT.
4. **Tool keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns a single tier word.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The payload is capped at 500 characters of user input (`p[:500]`) to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a specific operational domain:

| Module | Function |
|--------|----------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning tasks |
| `contract_ops.py` | Contract validation and checks |

### Known Target Identifiers

The router recognizes these hostnames and file extensions as signals that a prompt is operational rather than conversational: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed on Ubuntu compute nodes (default target: `thinkpad-p53`) via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System user | `maynard` (default) |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model ONNX weights and JSON config are fetched from HuggingFace via base64-encoded URLs.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the core AI master process, ensuring the router triage endpoint is available at boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RCA** | Root-Cause Analysis — systematic investigation to identify the fundamental reason for a fault or failure. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Idempotency** | The property of an operation producing the same result whether run once or multiple times. |
| **Systemd** | The init system and service manager on modern Linux distributions, responsible for starting and monitoring services. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks. |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) determining which model or toolchain handles a request. |
| **Guardrails** | Constraints and validation rules that prevent AI agents from taking unauthorized or unsafe actions. |
| **Piper** | A fast, local neural TTS system optimized for edge and embedded hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:06 AM EST.*
