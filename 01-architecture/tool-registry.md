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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function defaults to STRATEGY if strategy keywords are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The payload is capped at 500 characters of user input to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that the AI agent can invoke. Recent additions include:

- **`architect_ops.py`** — Architect-level operations for system design tasks.
- **`dom_verify.py`** — Domain verification operations.

These modules are invoked by the kanban runner after a prompt has been classified and dispatched to the appropriate model tier. The tools handle the actual execution—file reads/writes, git commands, RCA workflows, state management, and contract enforcement.

### Guardrails

The registry enforces guardrails at multiple levels:

- **Tier isolation** — Each tier maps to a specific model size, preventing lightweight models from attempting complex multi-file surgery.
- **Keyword gating** — Strategy-level keywords are checked before any LLM call, ensuring high-stakes requests never accidentally route to a small model.
- **Timeout enforcement** — The fallback LLM call has a hard 2.5-second timeout, preventing triage from becoming a bottleneck.
- **State locking (`state_lock.py`)** — Prevents concurrent conflicting operations on shared resources.
- **Replay gating (`replay_gate.py`)** — Controls whether operations can be replayed, preventing duplicate side effects.

## Deployment & Wiring

### Service Deployment

Raphael services are deployed via Ansible playbooks across the homelab:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd service running under a dedicated `raphael` system user (nologin shell, no home directory). The playbook creates the install directory at `/opt/raphael-mapper`, sets up a Python virtual environment, and installs mapper dependencies. The service listens on port **8003**.

### TTS Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up the Piper TTS engine at `/opt/piper` with the `en_US-amy-medium` voice model (ONNX format, downloaded from HuggingFace). The Raphael TTS pipeline lives at `/opt/raphael-tts`.

### AI Master Deployment (`deploy_ai_master.yml`)

Handles systemd unit creation and configuration for the core AI master service, ensuring the router triage endpoint is available for inference requests.

### Network Wiring

The router triage module communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`). All communication uses standard HTTP POST to `/chat/completions` with JSON payloads. No external network calls are made during triage—everything stays on the local network or localhost.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults |
| **RAG** | Retrieval-Augmented Generation — technique that supplements LLM responses with retrieved knowledge base content |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis and mapping |
| **ONNX** | Open Neural Network Exchange — open format for representing machine learning models |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **JSON** | JavaScript Object Notation — lightweight data interchange format |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web |
| **Triage** | Rapid classification/prioritization of incoming requests to determine handling path |
| **Guardrails** | Safety constraints that prevent AI systems from taking unintended or dangerous actions |
| **Systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Ansible** | Automation

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:46 PM EST.*
