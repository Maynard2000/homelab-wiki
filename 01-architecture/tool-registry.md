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
| STRATEGY | `@32b`, `@strategist`, architecture, multi-file | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. A prompt ≥601 characters also auto-escalates to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log`, and `inventory` route to CODE.
5. **LLM fallback** — For anything ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, create, delete files |
| `git_ops.py` | Clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | High-level architecture operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Heartbeat monitoring and reporting |

### Guardrails

- The triage system prompt (`TRIAGE_SYSTEM`) enforces single-word output, preventing prompt injection from expanding scope.
- The LLM fallback caps input at 500 characters (`p[:500]`) to bound token usage.
- `state_lock.py` and `replay_gate.py` prevent duplicate or conflicting tool executions.
- `contract_ops.py` validates that tool invocations conform to expected schemas before execution.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |
| Router Inference | local endpoint | via `ROUTER_URL` |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a compute node (default: `thinkpad-p53`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON) from HuggingFace.

**`deploy_ai_master.yml`** handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path.

### Systemd Integration

Services run under dedicated system users with minimal privileges. The `deploy_ai_master.yml` playbook manages systemd unit files, ensuring services start on boot and restart on failure. The `heartbeat_ops.py` tool module provides ongoing health monitoring for deployed services.

### Wiring Summary

The router triage module sits at the ingress point—all prompts pass through `classify_tier()` before reaching any model or tool. The kanban tool modules are invoked downstream by the dispatched agent. Ansible playbooks handle initial provisioning and ongoing deployment of supporting services (mapper, TTS) that the tool modules may call during execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **DNS** | Domain Name System — the internet's directory for resolving domain names to IP addresses |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, often used for AI inference |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM generation with external knowledge retrieval |
| **TTS** | Text-to-Speech — technology that converts written text into spoken audio |
| **Triage** | The process of quickly classifying and prioritizing incoming requests (borrowed from medical terminology) |
| **Idempotent** | A property of operations that

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:27 AM EST.*
