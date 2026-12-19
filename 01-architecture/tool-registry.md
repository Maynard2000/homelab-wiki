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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ reasoning model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's CHAT.
5. **Tool-trigger CODE gate** — Keywords like `hardware`, `status`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `search`, `rag`, `wiki` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, prompt truncated to 500 characters, timeout 2.5 seconds. No external API keys or cloud dependencies are involved.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, list, and diff files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and branch management.
- **`rca_ops.py`** — Root-cause analysis workflows for incident diagnosis.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay protection to prevent duplicate action execution.
- **`state_lock.py`** — Pessimistic locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning and diagram generation.
- **`contract_ops.py`** — Service contract validation and enforcement.
- **`heartbeat_ops.py`** — Node health monitoring and heartbeat registration.

### Guardrails

The registry enforces several guardrails:

- **Single-tier assignment** — Every prompt resolves to exactly one tier; no multi-tier fan-out.
- **Deterministic overrides** — `@mention` tags always win over keyword or LLM classification.
- **Fail-safe defaults** — If the LLM fallback times out or errors, the system falls back to keyword matching, then defaults to CODE (the safest middle tier).
- **State locking** — `state_lock.py` prevents race conditions when multiple agents attempt concurrent operations on the same resource.
- **Replay gating** — `replay_gate.py` ensures idempotent execution, blocking duplicate tool invocations.

## Deployment & Wiring

### Hosts & Ports

| Host | Role | Port |
|------|------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | (default) |

### Ansible Playbooks

Deployment is managed through dedicated Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python virtual environment, and registers the `raphael-mapper` systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, targeting the appropriate compute node.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under the `raphael` system user. The mapper service (`raphael-mapper`) is configured with `become: true` in Ansible to ensure proper privilege escalation during installation. The TTS service runs under the deploying user (default `maynard`) with its own virtual environment isolation.

### Router Endpoint Wiring

The `ROUTER_URL` in `config.py` must point to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The triage module constructs requests using only `urllib.request`—no `requests` library, no async framework—keeping the dependency surface minimal and startup fast.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:03 PM EST.*
