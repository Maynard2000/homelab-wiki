# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B/35B-class model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known infrastructure targets (hostnames, file extensions), it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag`, and `search` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without touching triage logic.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating for idempotent execution |
| `state_lock.py` | State locking to prevent concurrent mutations |
| `architect_ops.py` | High-level architecture planning actions |
| `contract_ops.py` | Contract validation between services |

## Deployment & Wiring

### Service Deployment via Ansible

Raphael components are deployed across multiple hosts using dedicated Ansible playbooks:

| Hostname | Role | Port |
|----------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

**Raphael Mapper (`deploy_mapper.yml`):** Deploys to `orin-nano` under `/opt/raphael-mapper`. Creates a system user `raphael` with `/usr/sbin/nologin` shell, sets up a Python venv, and installs mapper dependencies. The service runs as `raphael-mapper` on port **8003**.

**Raphael TTS (`deploy_raphael_tts_ubuntu.yml`):** Deploys to `thinkpad-p53` (configurable via `target_worker` variable). Installs system packages including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX weights and JSON config from HuggingFace. The installation directory is `/opt/raphael-tts` with Piper at `/opt/piper`.

**AI Master (`deploy_ai_master.yml`):** Deploys the core AI master service with a systemd unit file copied to the target host.

### Key Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Router Triage (inference) | local | via `ROUTER_URL` |

### Guardrails Summary

- **Triage timeout:** 2.5 seconds hard cap on LLM fallback calls.
- **Prompt truncation:** Only the first 500 characters are sent to the triage model.
- **Deterministic output:** `temperature: 0.0` and `max_tokens: 6` ensure reproducible classifications.
- **State locking:** `state_lock.py` prevents concurrent tool execution conflicts.
- **Replay gating:** `replay_gate.py` ensures idempotent operations can be safely re-run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct) |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of faults |
| **DNS** | Domain Name System — the internet's directory translating domain names to IP addresses |
| **Venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts |
| **Idempotent** | An operation that produces the same result whether run once or multiple times |
| **Kanban** | A visual task management methodology; here refers to the runner that executes tool modules |
| **Triage** | Rapid classification/prioritization of incoming requests to determine routing |
| **Systemd** | The init system and service manager on Linux; manages daemon lifecycle |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:08 AM EST.*
