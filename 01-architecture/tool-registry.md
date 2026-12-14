# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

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

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters are automatically escalated to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` route to STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `inventory`, `rag`, `wiki`, and `log` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.
7. **Final fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tooling agents call post-routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, status |
| `rca_ops.py` | Root-cause analysis operations |
| `state_lock.py` | Concurrency-safe state locking |

### Deployment Targets & Playbooks

Raphael services deploy across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

**Raphael AST Mapper** (`deploy_mapper.yml`) runs on `orin-nano` as a systemd service under a dedicated `raphael` system user (nologin shell, no home directory). It creates a Python venv at `/opt/raphael-mapper/venv` and listens on port **8003**.

**Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (or a configurable `target_worker`). It installs system dependencies via apt—`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `python3-pip`, `curl`—and sets up a Piper TTS pipeline using the `en_US-amy-medium` voice model. The ONNX model and its JSON config are fetched from Hugging Face via base64-encoded URLs.

The `deploy_ai_master.yml` playbook handles the core AI master service deployment, including systemd unit file creation.

### Guardrails & Safety

- **Timeout enforcement** — The triage LLM call is capped at 2.5 seconds; failure falls through to deterministic keyword matching.
- **State locking** — `state_lock.py` prevents concurrent tool invocations from corrupting shared state.
- **System user isolation** — Deployed services run under dedicated system accounts with no login shell, minimising attack surface.
- **Tier escalation bias** — The classifier defaults to STRATEGY on failure rather than CODE, ensuring complex requests are never under-served.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure |
| **TTS** | Text-to-Speech — synthesising spoken audio from written text |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis and mapping |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language |
| **RAG** | Retrieval-Augmented Generation — combining a retrieval system with a generative model to ground responses in external knowledge |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages |
| **systemd** | The init system and service manager used by most modern Linux distributions to manage daemons and services |
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration |
| **Kanban** | A visual workflow management method; here it refers to the task-tracking system that drives agent tool execution |
| **Triage** | The process of quickly classifying and prioritising incoming requests—in this case, routing prompts to the correct AI tier |
| **Piper** | A fast, local neural TTS system optimised for edge and embedded hardware |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:41 AM EST.*
