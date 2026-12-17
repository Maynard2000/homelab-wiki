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

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or any prompt ≥601 characters forces STRATEGY.
2. **STRATEGY keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately escalate to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **CODE tool triggers** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log`, and `list` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks STRATEGY triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection and inspection |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay attack gating and validation |
| `state_lock.py` | Distributed state locking to prevent conflicts |
| `architect_ops.py` | Architecture diagram and plan generation |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node health and heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic LLM calls** — `temperature: 0.0` and `max_tokens: 6` ensure the fallback model returns a single-word classification, not a creative response.
- **Prompt truncation** — Only the first 500 characters of a prompt are sent to the fallback model, bounding inference cost.
- **Timeout enforcement** — The 2.5-second timeout on the LLM call prevents triage from becoming a bottleneck.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router Inference | Local endpoint | (via `ROUTER_URL`) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` with `/usr/sbin/nologin`, sets up a Python venv at `/opt/raphael-mapper`, and registers the `raphael-mapper` systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline to a configurable target worker (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up Piper TTS with the `en_US-amy-medium` voice model, and configures the service under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, handling the core orchestration layer.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under the `raphael` system user. The mapper service (`raphael-mapper`) is configured with `become: true` in Ansible to ensure proper privilege escalation during installation. The TTS pipeline runs under the deploying user (default: `maynard`) with its own virtual environment isolated from system Python.

### Wiring Summary

The router triage module sits at the entry point of every prompt. It reads `ROUTER_URL` from `config.py` to locate the local inference endpoint. Once classified, the prompt is dispatched to the appropriate model tier, which then invokes the relevant Kanban tool modules to execute the task. The Ansible playbooks ensure all downstream services are deployed, configured, and running as systemd services on their designated hosts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy with domain-specific knowledge. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names (e.g., `example.com`) into IP addresses. |
| **LLM** | Large Language Model — an AI model trained on vast text data

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:21 PM EST.*
