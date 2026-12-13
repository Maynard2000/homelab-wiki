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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — If no rule matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing useful, the function re-checks strategy triggers and defaults to CODE.

### Key Configuration Values

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for the local inference endpoint |
| `TRIAGE_SYSTEM` | Hardcoded in `router_triage.py` | System prompt instructing the 3B model to classify tiers |
| `max_tokens: 6` | Hardcoded | Limits LLM response to a single tier word |
| `timeout: 2.5s` | Hardcoded | Caps triage latency to keep UX snappy |

### Guardrails

- **No external dependencies** — Only `json` and `urllib.request` are imported; no pip packages required.
- **Deterministic temperature** — The fallback LLM call uses `temperature: 0.0` to ensure reproducible classifications.
- **Prompt truncation** — User prompts are capped at 500 characters for the LLM call to prevent token blowout.
- **Graceful degradation** — If the LLM endpoint is unreachable, the function falls through to keyword-based defaults rather than erroring.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple nodes using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### Deploy Mapper (`deploy_mapper.yml`)

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Virtual environment**: Python 3 venv created under the install directory
- **Service port**: `8003`
- **Systemd unit**: Managed via `ansible.builtin.copy` to the systemd directory

### Deploy TTS (`deploy_raphael_tts_ubuntu.yml`)

Deploys the Raphael Text-to-Speech server and pipeline:

- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Target host**: Defaults to `thinkpad-p53`, overridable via `target_worker` variable

### Deploy AI Master (`deploy_ai_master.yml`)

Handles deployment of the primary AI orchestration service, including systemd unit file creation via `ansible.builtin.copy`.

### Port & Network Summary

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| raphael-tts | `thinkpad-p53` | (internal) |
| ai-master | (varies) | (varies) |

### Systemd Integration

All Raphael services are managed as systemd units. The Ansible playbooks use `ansible.builtin.copy` to place unit files and `ansible.builtin.systemd` to enable and start services, ensuring they survive reboots and integrate with standard `journalctl` logging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to ground its responses. |
| **TTS** | Text-to-Speech — converting written text into spoken audio, used here with the Piper voice engine. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) that power Raphael's reasoning tiers. |
| **JSON** | JavaScript Object Notation — the lightweight data format used for API payloads between services. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and log. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks. |
| **CHAT tier** | The lightest routing

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:51 PM EST.*
