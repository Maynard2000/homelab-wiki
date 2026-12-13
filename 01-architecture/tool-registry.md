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
2. **Prompt length heuristic** — Prompts ≥ 601 characters are automatically escalated to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` route to STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart`, and `inventory` route to CODE.
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Known Hostnames & File Extensions

The router recognises these targets to prevent short-prompt CHAT misclassification:

`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

### Guardrail Principles

- **Deterministic first** — Rules fire before any model call, keeping latency low and behaviour predictable.
- **Fail-safe to CODE** — If all else fails, CODE is the default because it is the most reversible tier.
- **No side effects in triage** — The classifier is read-only; it never executes tools or modifies state.

## Deployment & Wiring

### Router Triage

`router_triage.py` imports `ROUTER_URL` from a local `config` module and communicates with the inference server over HTTP POST to `/chat/completions`. It runs in-process with the main Raphael orchestrator—no separate systemd unit or port is required.

### Raphael Mapper Service

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Item | Value |
|------|-------|
| Host | `orin-nano` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv under service user |

The playbook creates the system user, install directory, virtual environment, and installs mapper dependencies. The service runs as a systemd unit named `raphael-mapper`.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default `thinkpad-p53`):

| Item | Value |
|------|-------|
| Host | `thinkpad-p53` (default worker) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System deps | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system packages via `apt`, sets up the Piper TTS engine, downloads the ONNX voice model, and configures the pipeline.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles the core AI orchestration layer, including systemd unit creation and service registration on the primary AI host.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies relevant documents or context to a model before generation, improving accuracy. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on modern Linux; manages daemons, startup order, and logging. |
| **Ansible playbook** | A YAML file defining ordered tasks to automate configuration and deployment across hosts. |
| **triage** | Borrowed from medical terminology — the process of quickly assessing and routing an item to the right handler. |
| **waterfall** | A sequential decision pattern where each rule is checked in order until one matches. |
| **fail-safe** | A design principle where the system defaults to the safest or most reversible option when uncertain. |
| **`@mention`** | An explicit user override in the prompt (e.g., `@32b`) that bypasses automatic classification. |
| **Piper** | A fast, local neural TTS engine optimised for edge and embedded hardware. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:12 PM EST.*
