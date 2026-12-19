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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
7. **Final fallback** — If the LLM call fails or returns an unrecognised word, the classifier defaults to STRATEGY if strategy keywords are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

Key configuration values:

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | Local inference endpoint | OpenAI-compatible API base |
| `max_tokens` | 6 | Limits fallback model output |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5s | Hard cap on fallback latency |

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` exposes a callable interface that AI agents invoke post-routing. These modules handle the actual work: reading/writing files, executing git commands, performing root-cause analysis, verifying domain state, gating replays, locking state, and managing heartbeats. The tool registry governs which tools are available to which tier—CODE-tier agents get file and git tools; STRATEGY-tier agents additionally get architect, contract, and RCA tools.

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic fallback** — `temperature: 0.0` ensures the same ambiguous prompt always classifies the same way.
- **Graceful degradation** — If the LLM fallback times out or errors, the classifier falls through to keyword-based defaults rather than blocking.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from conflicting.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of tool calls.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service (`raphael-mapper`) on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under its own systemd unit, managed by the respective Ansible playbook. The `deploy_ai_master.yml` playbook copies the systemd unit file to the target host. Services run under dedicated system users with `/usr/sbin/nologin` shells and no home directories for security isolation.

### Wiring Summary

The router triage sits upstream of all AI agent dispatch. Incoming prompts hit `classify_tier()`, which returns a tier string. The dispatcher then selects the appropriate model endpoint and tool set based on that tier. Tool modules are invoked by the agent runtime after model inference completes. The entire pipeline—triage → route → infer → tool execution—runs within the homelab's local network with no external API calls.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of a fault or failure. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **API** | Application Programming Interface — a set of definitions for how software components interact. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used throughout the stack.

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:48 PM EST.*
