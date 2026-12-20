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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B/35B-class model |

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length gate** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, the system defaults to STRATEGY if strategy triggers are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The LLM fallback call uses these fixed parameters:

| Parameter | Value |
|-----------|-------|
| Model | `qwen2.5-3b-instruct` |
| Max tokens | 6 |
| Temperature | 0.0 |
| Timeout | 2.5 seconds |
| Prompt truncation | First 500 characters |

The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution. Recent changes include updates to `architect_ops.py` and `dom_verify.py`. These modules handle the operational side—once a prompt is classified and dispatched to the appropriate model, the model invokes these tools to perform actual work (file edits, git commits, diagnostics, domain checks, state management).

### Known Hostnames & File Extensions

The router recognizes these targets as signals that a prompt is likely operational (CODE or STRATEGY, not CHAT):

`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, and file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael-related services are deployed across the homelab using Ansible playbooks. Key deployments:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user (nologin shell, no home directory). It creates a Python virtual environment at `/opt/raphael-mapper/venv` and listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to a configurable worker node (defaults to `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The TTS pipeline uses the **Piper** voice engine with the `en_US-amy-medium` voice model, installed under `/opt/piper`.

### Systemd Integration

Services are managed via systemd units deployed through Ansible. The `deploy_ai_master.yml` playbook handles systemd unit file creation and service registration for the AI master node.

### Port Summary

| Service | Port |
|---------|------|
| Raphael AST Mapper | 8003 |
| Local inference (router) | Configured via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM responses with retrieved knowledge base content. |
| **Triage** | The process of quickly classifying and routing incoming requests to the appropriate handler. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **Ansible** | An automation tool for configuring, deploying, and managing systems using YAML playbooks. |
| **Piper** | A fast, local neural TTS system used for voice synthesis. |
| **Kanban** | A workflow management method; here it refers to the task runner that executes AI-driven operations. |
| **Guardrails** | Rules and constraints that prevent the AI system from taking unintended or unsafe actions. |
| **Tier** | A classification level (CHAT, CODE, STRATEGY) determining which model and tools handle a request. |
| **`@mention`** | An explicit prefix in a prompt (e.g., `@14

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:30 AM EST.*
