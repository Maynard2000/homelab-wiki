# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. A prompt ≥ 601 characters also auto-escalates to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `restart`, `service`, `gpu`, and `inventory` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On any exception or unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

The `TRIAGE_SYSTEM` prompt embedded in `router_triage.py` acts as the authoritative classification contract. It instructs the fallback model to reply with **only one word** (`CHAT`, `CODE`, or `STRATEGY`), preventing hallucinated multi-word responses from breaking the dispatch pipeline.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS (Piper) | `thinkpad-p53` | — |
| AI Master | (per playbook) | — |

The AST Mapper runs under a dedicated system user `raphael` with a Python venv at `/opt/raphael-mapper`. The TTS pipeline installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) at `/opt/raphael-tts`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Key Action |
|----------|-------------|------------|
| `deploy_mapper.yml` | `orin-nano` | Creates user, venv, installs mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Installs deps, Piper voice |
| `deploy_ai_master.yml` | (worker) | Deploys systemd unit |

All playbooks use `become: true` for privilege escalation. The mapper playbook creates a system user with `/usr/sbin/nologin` shell and no home directory, enforcing least-privilege execution. The TTS playbook defaults its target via `target_worker` variable with a fallback to `thinkpad-p53`.

### Port & Service Summary

- **Port 8003** — Raphael AST Repo & Web Contract Mapper on `orin-nano`
- **ROUTER_URL** — Configured in `config.py`; points to the local inference endpoint for triage fallback calls
- **Systemd units** — Deployed via Ansible `copy` module for persistent service management

### Triage Integration

The triage module imports `ROUTER_URL` from a local `config` module, keeping endpoint configuration out of code. The HTTP call uses `urllib.request` with a 2.5-second timeout, ensuring the router never blocks the main pipeline indefinitely.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before the model generates a response. |
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware using ONNX models. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages daemons, their startup order, and restart policies. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate on remote hosts. |
| **`become: true`** | An Ansible directive meaning "run this task with elevated (sudo) privileges." |
| **TRIAGE_SYSTEM** | The system prompt sent to the fallback LLM that constrains its output to a single classification word. |
| **`ROUTER_URL`** | The base URL of the local OpenAI-compatible inference endpoint used for triage fallback. |
| **Waterfall classification** | A decision pattern where multiple checks are evaluated in priority order; the first match wins. |
| **Guardrail** | A constraint or rule that prevents a system from taking an unintended or unsafe action. |
| **`max_tokens: 6`** | Limits the LLM response to 6 tokens, ensuring fast, minimal output for classification. |
| **`temperature: 0.0`** | Sets the LLM sampling to deterministic (no randomness), critical for reproducible routing decisions. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:43 AM EST.*
