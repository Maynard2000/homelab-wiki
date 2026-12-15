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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` follows a strict decision cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known infrastructure targets (hostnames, file extensions), it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, and `search` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the function re-checks strategy triggers; otherwise it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `trace_ops.py` | Trace and log retrieval operations |
| `state_lock.py` | Prevent concurrent conflicting operations |
| `contract_ops.py` | Enforce API and service contracts |

### Deployment Targets

The registry and its supporting services deploy across multiple homelab nodes:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | — |

## Deployment & Wiring

### Ansible Playbooks

Deployment is fully automated via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python virtual environment, and installs mapper dependencies. The service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to a configurable worker node (defaults to `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file, ensuring the service starts on boot and restarts on failure.

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory, enabling automatic startup and crash recovery. The `raphael` system user runs with `/usr/sbin/nologin` shell and no home directory for security hardening.

### Guardrails

The registry enforces several guardrails:

- **Deterministic classification** — `temperature: 0.0` on the fallback LLM call eliminates randomness.
- **Timeout enforcement** — The 2.5-second timeout on the inference call prevents routing stalls.
- **State locking** — `state_lock.py` prevents concurrent conflicting tool executions.
- **Replay gating** — `replay_gate.py` ensures operations are not accidentally re-executed.
- **Contract enforcement** — `contract_ops.py` validates that tool outputs conform to expected schemas before dispatch.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping |
| **RCA** | Root-Cause Analysis — systematic process of identifying the fundamental reason for a fault |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **API** | Application Programming Interface — defined contract for how software components communicate |
| **RAG** | Retrieval-Augmented Generation — technique combining document retrieval with LLM generation |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Kanban** | Visual workflow management system for tracking task states and progress |
| **Systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Ansible** | Automation tool for configuring and deploying software across multiple hosts |
| **Piper** | A fast, local neural TTS system used for voice synthesis |
| **Guardrails** | Safety constraints that prevent misrouting, unsafe operations, or runaway execution |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:19 AM EST.*
