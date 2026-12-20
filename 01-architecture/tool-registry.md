# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer that classifies, routes, and executes every incoming prompt across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring each request lands on the appropriate model or toolchain without manual intervention.

Two cooperating subsystems make this work:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), contract operations (`contract_ops.py`), and heartbeat operations (`heartbeat_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The routing side is intentionally minimal—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution. These cover the full operational surface: file CRUD, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture planning, contract management, and heartbeat monitoring.

### Deployment Playbooks

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks from `homelab-iac`:

| Service | Host | Port | Dir |
|---------|------|------|-----|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

The `deploy_mapper.yml` playbook targets `orin-nano` and performs:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Creates `/opt/raphael-mapper` owned by `raphael`.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs mapper dependencies and configures the service on **port 8003**.

### Raphael TTS Server

The `deploy_raphael_tts_ubuntu.yml` playbook targets `thinkpad-p53` (configurable via `target_worker` variable) and:

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up the Piper TTS pipeline at `/opt/raphael-tts` with voice model `en_US-amy-medium`.
- Downloads ONNX voice model and JSON config from HuggingFace (base64-encoded URLs in playbook vars).
- Creates `/opt/piper` for the Piper inference engine.

### AI Master

The `deploy_ai_master.yml` playbook deploys the core AI orchestration service as a **systemd unit**, ensuring it starts on boot and restarts on failure.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | (ROUTER_URL) | HTTP/JSON |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental reason for a fault. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **CRUD** | Create, Read, Update, Delete — basic operations for persistent data. |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format. |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web. |
| **systemd** | Linux init system and service manager controlling startup, restart, and logging. |
| **Ansible** | Automation tool for configuring and deploying software across multiple hosts via YAML playbooks. |
| **Kanban** | Visual workflow management system for tracking tasks through stages. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing. |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment. |
| **Guardrails** | Constraints and rules that prevent AI agents from taking unauthorized or unsafe actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:46 AM EST.*
