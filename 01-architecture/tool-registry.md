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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥601 chars → STRATEGY.
2. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd".
3. **Short-message heuristic** — ≤4 words with no known host/file target → CHAT.
4. **Tool keyword triggers** — "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", etc. → CODE.
5. **LLM fallback** — Sends truncated prompt (first 500 chars) to `qwen2.5-3b-instruct` with a strict one-word classification system prompt, 2.5 s timeout.
6. **Final default** — If the LLM call fails or returns an unparseable response, falls back to STRATEGY if strategy keywords are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded with `max_tokens: 6`, `temperature: 0.0`, and a system prompt that demands a single-word answer (CHAT, CODE, or STRATEGY). This keeps inference cost near zero.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that the AI agent can invoke. Recent changes to `architect_ops.py` indicate active development on the architecture-level tooling. The modules cover the full operational surface:

- **File & Git** — `file_ops.py`, `git_ops.py`
- **Diagnostics** — `rca_ops.py`, `trace_ops.py`
- **Governance** — `dom_verify.py`, `replay_gate.py`, `state_lock.py`, `contract_ops.py`
- **Infrastructure** — `architect_ops.py`, `heartbeat_ops.py`

### Deployment Targets

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install dir → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (default, overridable via `target_worker`)
- **User:** `maynard` (or `ansible_user`)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets:** Downloaded from HuggingFace (base64-encoded URLs in playbook vars for the `en_US-amy-medium` ONNX model and its JSON config).

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI orchestration service as a systemd unit. The playbook copies the systemd unit file to the target host and enables the service.

### Router Triage Wiring

`router_triage.py` is imported directly by the dispatch layer. It requires no systemd unit of its own—it runs in-process. The only network call is the optional LLM fallback to `ROUTER_URL/chat/completions`. The `ROUTER_URL` must point to a running inference server (e.g., Ollama or vLLM) serving `qwen2.5-3b-instruct`.

### Guardrails Summary

- **No external API calls** — All inference is local.
- **Timeout enforcement** — 2.5 s hard cap on LLM triage fallback.
- **Deterministic fallback** — If the LLM is unreachable, keyword-based defaults apply (STRATEGY for architecture keywords, CODE otherwise).
- **State locking** — `state_lock.py` prevents concurrent conflicting operations.
- **Replay gating** — `replay_gate.py` ensures idempotent execution of tool calls.
- **Contract verification** — `contract_ops.py` and `dom_verify.py` validate that tool outputs conform to expected schemas before returning results.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine designed for edge devices; used here for the Raphael

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:39 PM EST.*
