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

## Configuration & Components

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` applies a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace capture & replay |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architect-level ops |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat monitoring |

### Recent Change: `architect_ops.py`

The latest commit touches `ee-kanban-runner/app/tools/architect_ops.py`, extending the architect operations module. This module handles high-level structural decisions—multi-file surgery coordination, architecture validation, and strategy-tier task orchestration.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across the homelab using Ansible playbooks stored in `homelab-iac/`.

**Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`):

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Service user | `raphael` (system, nologin) |

The playbook creates a dedicated system user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs mapper dependencies.

**Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`):

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default worker) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

This playbook installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up the Piper TTS pipeline, and deploys the voice model via base64-encoded HuggingFace URLs.

**AI Master** (`deploy_ai_master.yml`): Deploys the core AI master service with a systemd unit file, ensuring the orchestration layer starts on boot.

### Port & Service Map

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Router Triage | (local inference) | via `ROUTER_URL` |
| AI Master | (master node) | systemd-managed |

### Guardrails Summary

- **No external dependencies** in triage—only `urllib` and `json`.
- **Timeout ceiling** of 2.5 seconds on the LLM fallback call.
- **Deterministic fallback** to STRATEGY if all else fails, preventing unsafe CODE-tier execution on ambiguous prompts.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from conflicting.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of tool actions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root-Cause Analysis — the process of identifying the fundamental reason for a fault or failure. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating a response, grounding outputs in real data. |
| **Triage** | Borrowed from medicine: rapidly assessing incoming requests to determine priority and routing. |
| **Kanban** | A visual workflow management method using cards on a board to track work items through stages. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times—safe to retry. |
| **Systemd** | The init system and service manager on modern Linux; manages da

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:01 AM EST.*
