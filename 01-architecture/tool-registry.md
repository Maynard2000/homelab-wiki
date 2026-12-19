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

### Triage Decision Layers (in order)

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `wiki` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is 2.5 seconds.
6. **Final fallback** — If the model call fails, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read/write/create files on target hosts |
| `git_ops.py` | Clone, commit, push, branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., an Ollama or vLLM server).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the 3B model during fallback classification. It instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.
- **Prompt truncation** — Only the first 500 characters of the user prompt are sent to the fallback model, keeping token usage minimal.

## Deployment & Wiring

### Router Triage

`router_triage.py` is a pure-Python module with no systemd unit of its own. It is imported by the dispatcher layer inside `ee-kanban-runner` and called synchronously. Its only runtime dependency is Python's standard library (`json`, `urllib.request`).

### Related Deployments

The Raphael ecosystem includes several Ansible-managed services that the tool modules interact with:

| Service | Host | Port | Playbook |
|---------|------|------|----------|
| Raphael AST Mapper | `orin-nano` | 8003 | `deploy_mapper.yml` |
| Raphael TTS Server | `thinkpad-p53` | — | `deploy_raphael_tts_ubuntu.yml` |
| AI Master | varies | — | `deploy_ai_master.yml` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under the `raphael` system user on `orin-nano`, installed to `/opt/raphael-mapper` with its own Python venv. It listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper TTS engine with the `en_US-amy-medium` voice model into `/opt/raphael-tts` and `/opt/piper`.

The **AI Master** (`deploy_ai_master.yml`) deploys the primary orchestration service with a systemd unit, serving as the main entry point that feeds prompts into the triage pipeline.

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` to a local endpoint.
- **Deterministic overrides** — `@mention` tags bypass all heuristics.
- **Fail-safe default** — If the model is unreachable, the system falls back to keyword matching, then defaults to CODE (the safest middle tier).
- **State locking** (`state_lock.py`) prevents concurrent tool execution conflicts.
- **Replay gating** (`replay_gate.py`) blocks duplicate or stale task submissions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **TLD** | Top-Level Domain — the suffix of a domain name (e.g., `.com`, `.org`). |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:09 AM EST.*
