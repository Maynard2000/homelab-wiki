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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `restart`, `service`, `gpu`, `inventory` route to CODE.
5. **LLM fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Guardrail Constants

The `TRIAGE_SYSTEM` prompt embedded in `router_triage.py` acts as the authoritative classification contract. It instructs the fallback model to reply with **only one word**: `CHAT`, `CODE`, or `STRATEGY`. This prevents hallucinated routing decisions and keeps the classifier deterministic.

### Deployment Playbooks

The registry's supporting services are deployed via Ansible playbooks:

| Playbook | Target Host | Port |
|----------|-------------|------|
| `deploy_mapper.yml` | `orin-nano` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — |
| `deploy_ai_master.yml` | AI master node | — |

The **AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated system user (`raphael`) with a Python venv at `/opt/raphael-mapper`. The **TTS Server** (`deploy_raphael_tts_ubuntu.yml`) installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Piper voice models (`en_US-amy-medium`) at `/opt/raphael-tts`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Pipeline | `thinkpad-p53` | varies |
| AI Master | ai-master node | varies |

### Systemd & User Setup

All Raphael services follow a consistent pattern:

- A dedicated **system user** is created with `shell: /usr/sbin/nologin` and `create_home: false`.
- An **install directory** is created under `/opt/` with `0755` permissions owned by the service user.
- A **Python virtual environment** is bootstrapped via `python3 -m venv` with an idempotent `creates` guard.
- A **systemd unit** is deployed via `ansible.builtin.copy` to ensure the service starts on boot and restarts on failure.

### Router URL Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint. The triage module makes a single `POST` to `{ROUTER_URL}/chat/completions` with a standard OpenAI-compatible JSON payload. No authentication headers are required on the local network.

### Playbook Execution

Playbooks are run from the `homelab-iac` repository. The TTS playbook accepts a `target_worker` variable (defaulting to `thinkpad-p53`), making it reusable across compute nodes. The mapper playbook targets `orin-nano` exclusively and uses `become: true` for privilege escalation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM context before generation, improving factual accuracy. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used by the mapper to understand code relationships. |
| **TTS** | Text-to-Speech — the subsystem that converts written text into spoken audio using models like Piper. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) that power Raphael's reasoning tiers. |
| **JSON** | JavaScript Object Notation — the lightweight data format used for all API payloads between services. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; Raphael services run as systemd units for automatic startup and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks and SSH. |
| **Piper** | A fast, local neural TTS engine used by the Raphael TTS pipeline. |
| **`@mention`** | A user-supplied prefix (e.g., `@32b`) that overrides automatic tier classification and forces a specific routing tier. |
| **Guardrail** | A constraint or rule that prevents the system from taking unintended actions—in this case, the strict one-word output contract for triage classification. |
| **Idempotent** | A task that produces the same result whether run once or multiple times; Ansible playbooks use `creates` guards to achieve this. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:45 AM EST.*
