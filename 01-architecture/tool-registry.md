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

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Prompt length heuristic** — Prompts ≥ 601 characters are automatically escalated to STRATEGY, reflecting the assumption that long prompts involve complex planning.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, and `log` route to CODE.
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Known Hostnames & File Extensions

The classifier maintains a list of known infrastructure targets used in the short-prompt guard: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, and `.html` also count as known targets.

### Configuration Dependency

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint address decoupled from the triage logic. This allows the same triage script to work across environments by swapping the config module.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Component | Detail |
|-----------|--------|
| Host | `orin-nano` |
| Service User | `raphael` (system, nologin) |
| Install Dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv at `/opt/raphael-mapper/venv` |

The playbook creates a dedicated system user, sets up the install directory with `0755` permissions, provisions a Python virtual environment, and installs mapper dependencies. The service runs as a systemd unit named `raphael-mapper`.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable Ubuntu compute node (defaults to `thinkpad-p53`):

| Component | Detail |
|-----------|--------|
| Host | `thinkpad-p53` (default) |
| User | `maynard` (configurable) |
| TTS Dir | `/opt/raphael-tts` |
| Piper Dir | `/opt/piper` |
| Voice Model | `en_US-amy-medium` |

System dependencies installed via `apt`: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model and its JSON config are fetched from HuggingFace via base64-encoded URLs stored in playbook vars.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles the core AI master node deployment, including systemd unit creation for the primary inference service.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Web Contract Mapper | `orin-nano` | `8003` |
| TTS Server | `thinkpad-p53` | varies |
| Router Inference | local endpoint | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **RAG** — Retrieval-Augmented Generation. A technique where relevant documents are fetched and injected into the prompt context before the LLM generates a response, improving factual accuracy.
- **TTS** — Text-to-Speech. Converting written text into spoken audio output, used here via the Piper voice engine.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the mapper to analyze code structure.
- **LLM** — Large Language Model. A neural network trained on massive text corpora to generate and understand human language.
- **JSON** — JavaScript Object Notation. A lightweight data-interchange format used for API payloads between services.
- **venv** — Python Virtual Environment. An isolated Python environment that keeps project dependencies separate from the system Python.
- **systemd** — The default init system and service manager on most Linux distributions, responsible for starting and managing daemons.
- **Ansible** — An open-source automation tool for configuring, provisioning, and deploying software across multiple machines using YAML playbooks.
- **`@mention`** — A routing directive prefixed with `@` in a user prompt (e.g., `@32b`) that overrides automatic classification and forces a specific tier.
- **Waterfall classification** — A decision-making pattern where multiple checks are evaluated in priority order, and the first match wins.
- **`ROUTER_URL`** — The base URL of the local inference endpoint (e.g., an Ollama or vLLM server) used as the LLM fallback in triage.
- **`max_tokens`** — A parameter limiting how many tokens the LLM can generate in its response; set to 6 here since only a single word is needed.
- **`temperature: 0.0`** — Sets the LLM sampling to deterministic

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:24 PM EST.*
