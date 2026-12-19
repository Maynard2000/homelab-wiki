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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. No external dependencies are required—only `json` and `urllib.request` from the standard library.

### Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Guardrails

- **Prompt truncation** — User prompts are capped at 500 characters before LLM fallback to bound token usage.
- **Timeout enforcement** — The `urllib` call uses a 2.5-second timeout; failures silently fall through to the keyword-based default.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the fallback model produces a single, repeatable classification.
- **No side effects in triage** — The classifier is read-only; it never executes tools or modifies state.

## Deployment & Wiring

### Ports & Hosts

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. The service runs as `raphael-mapper` on port **8003**.

- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline to a configurable target worker (defaults to `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.

- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, handling the core orchestration layer.

### Systemd Integration

Each deployed service registers a systemd unit for automatic restart and boot-time activation. The mapper service (`raphael-mapper`) and TTS pipeline run under dedicated system users with minimal privileges (`/usr/sbin/nologin`, no home directory).

### Router Wiring

The router itself is not deployed as a standalone service. It is imported as a Python module (`from router_triage import classify_tier`) by the orchestration layer, which calls it synchronously before dispatching to the appropriate model endpoint. The `ROUTER_URL` config value points to the local inference server (e.g., Ollama or vLLM) hosting `qwen2.5-3b-instruct`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before generation. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring daemons. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:58 PM EST.*
