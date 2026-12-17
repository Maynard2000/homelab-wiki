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

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails or returns no usable token, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. Recent changes include updates to `dom_verify.py` for domain verification workflows. The modules cover the full operational surface: file and git manipulation, root-cause analysis, trace inspection, replay gating, state locking, architecture contracts, and heartbeat monitoring.

### Known Host Targets

The router recognizes these hostnames as CODE-tier signals when they appear in prompts: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. It creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the mapper package. The service runs on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the Raphael TTS Server & Pipeline to a configurable worker node (defaults to `thinkpad-p53`). It installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.

**`deploy_ai_master.yml`** handles the core AI master deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Systemd Integration

Services are managed as systemd units. The deploy playbooks use `become: true` for root-level access and create dedicated system users with `/usr/sbin/nologin` shells and no home directories, following least-privilege conventions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b, 14B, 32B variants). |
| **Kanban** | A visual workflow management method; here it refers to the task runner that orchestrates tool invocations. |
| **RCA** | Root Cause Analysis — systematic diagnosis of the underlying cause of a fault or failure. |
| **Triage** | Rapid classification/prioritization of incoming requests to determine how and where they should be handled. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Piper** | A fast, local neural TTS engine used for voice synthesis in the homelab. |
| **Guardrails** | Constraints and rules that prevent the AI system from taking unintended or unsafe actions. |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) determining which model handles a request. |
| **`@mention`** | An explicit user directive in a prompt (e.g., `@32b`) that overrides automatic tier classification. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:20 AM EST.*
