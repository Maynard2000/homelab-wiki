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

`router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Length heuristic** — Prompts of 601+ characters are unconditionally routed to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the model call fails or returns no match, the triage re-checks strategy triggers; otherwise it defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable toolchain. Recent changes include updates to `architect_ops.py` and `dom_verify.py`. Each module exposes functions that AI agents call post-routing. The modules cover the full operational surface: file and git manipulation, root-cause analysis, domain verification, replay gating, state locking, contract enforcement, and heartbeat monitoring.

### Key Configuration Values

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Lightweight classifier |
| Triage timeout | 2.5 seconds | Latency guard |
| `max_tokens` | 6 | Single-word response cap |
| `temperature` | 0.0 | Deterministic classification |

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across multiple homelab nodes using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as user `raphael` (system user, no login shell). Creates a Python virtual environment at `/opt/raphael-mapper/venv` and installs mapper dependencies. The service listens on **port 8003**.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to the Ubuntu compute node (defaults to `thinkpad-p53`). Installs system dependencies via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. Uses the Piper TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights from HuggingFace. Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

### AI Master Deployment (`deploy_ai_master.yml`)

Handles systemd unit creation and service registration for the core AI master process.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Via `ROUTER_URL` | HTTP/JSON |

All services run under dedicated system users with `become: true` privilege escalation. The TTS pipeline integrates with `yt-dlp` for audio sourcing and `ffmpeg` for format conversion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents before generating a response. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Triage** | Borrowed from medicine: rapid classification of incoming requests to determine priority and routing. |
| **Guardrails** | Constraints and rules that prevent AI systems from taking unauthorized or unsafe actions. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks. |
| **Piper** | A fast, local neural TTS engine optimized for edge and embedded hardware. |
| **Tier** | A classification level (CHAT, CODE, STRATEGY) that determines which model and tools handle a request. |
| **Fallback** | A default behavior activated when the primary decision path fails or produces no result. |
| **Deterministic** | Producing the same output every time for the same input (achieved via `temperature: 0.0`). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:48 PM EST.*
