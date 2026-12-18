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
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

## Configuration & Components

### Router Triage Decision Layers

`router_triage.py` evaluates prompts through a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — The remaining ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`). The model receives a system prompt instructing it to reply with exactly one word. The response is parsed for a tier match. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the endpoint configurable without touching triage logic.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level planning actions |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Heartbeat and health monitoring |

## Deployment & Wiring

### Service Deployments

Raphael-related services are deployed via Ansible playbooks targeting specific hosts:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Setup:** Creates a Python virtual environment under the install directory, installs mapper dependencies, and registers a systemd unit for persistent operation.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user` override)
- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Pipeline:** Sets up Piper TTS with the Amy medium voice model for text-to-speech output.

### AI Master Deployment (`deploy_ai_master.yml`)

The AI master service is deployed with a systemd unit file copied to the target host, ensuring the Raphael orchestration layer starts on boot and restarts on failure.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Configured via `ROUTER_URL` | HTTP/JSON |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structural representation of source code used for analysis and transformation. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to understand and generate language. |
| **JSON** | JavaScript Object Notation — a lightweight data format used for structured communication between services. |
| **HTTP** | HyperText Transfer Protocol — the standard protocol for requests and responses on the web. |
| **GPU** | Graphics Processing Unit — a specialized processor used for AI inference and parallel computation. |
| **RAM** | Random Access Memory — a computer's short-term working memory. |
| **DNS** | Domain Name System — resolves human-readable domain names into machine-readable IP addresses. |
| **Kanban** | A visual task management method; here it refers to the workflow system that tracks and dispatches AI agent tasks. |
| **Idempotent** | A property of operations that can be applied multiple

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:03 AM EST.*
