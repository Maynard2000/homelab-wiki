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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Default fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. Recent additions include:

- **`dom_verify.py`** — Domain verification operations for DNS and certificate checks.
- **`rca_ops.py`** — Root-cause analysis tooling for diagnosing failures across the homelab.

These modules are invoked post-routing and are the execution layer that turns a classified prompt into concrete actions.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across multiple nodes using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd service running under a dedicated `raphael` system user (nologin shell, no home directory). The playbook creates the install directory at `/opt/raphael-mapper`, sets up a Python virtual environment, and installs mapper dependencies. The service listens on **port 8003**.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys the Piper-based text-to-speech pipeline to an Ubuntu compute node (default: `thinkpad-p53`). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Uses the `en_US-amy-medium` voice model downloaded from HuggingFace. The service runs under the deploy user's home at `/opt/raphael-tts` with Piper binaries at `/opt/piper`.

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI orchestration service as a systemd unit. The playbook copies the systemd unit file and configures it for automatic startup.

### Router Triage Configuration

The triage module reads `ROUTER_URL` from `config.py`, pointing to the local inference endpoint. No external API keys or cloud dependencies are required—the entire routing pipeline runs on-premises.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **RCA** | Root Cause Analysis — a method for identifying the fundamental reason behind a failure or incident. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **DNS** | Domain Name System — the internet's directory that maps domain names to IP addresses. |
| **API** | Application Programming Interface — a set of definitions for how software components communicate. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange. |
| **systemd** | The init system and service manager on Linux that starts, stops, and monitors daemons. |
| **Ansible** | An automation tool that provisions and configures servers using YAML-based playbooks. |
| **venv** | Python Virtual Environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **Kanban** | A visual task management system using cards and columns to track work items through stages. |
| **`@mention`** | A routing override syntax (e.g., `@32b`) that forces a prompt to a specific tier or model. |
| **Piper** | A fast, local neural TTS engine optimized for edge and embedded hardware. |
| **triage** | The process of quickly classifying and prioritizing incoming requests before full processing. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:09 PM EST.*
