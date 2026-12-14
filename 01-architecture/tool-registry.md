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
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, the strategy triggers are re-checked; if none match, the default is CODE.

### Guardrails

- **Prompt truncation** — User input is capped at 500 characters for the LLM call to bound latency and token cost.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model returns a single word with no hallucination.
- **No external dependencies** — Only `urllib.request` and `json` from the standard library are used, keeping the module portable and fast.
- **Fail-safe default** — Any exception during the LLM call falls through to a keyword re-check, then defaults to CODE (the safest mid-tier).

### Deployed Raphael Services

The registry coordinates with several deployed services across the homelab:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |
| AI Master (systemd) | worker node | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under the `raphael` system user at `/opt/raphael-mapper`, using a Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` with Piper voice model `en_US-amy-medium`, requiring `ffmpeg`, `yt-dlp`, `espeak-ng`, and related dependencies.

## Deployment & Wiring

### Ports & Endpoints

| Component | Port / URL |
|-----------|-----------|
| Raphael AST Mapper | `8003` on `orin-nano` |
| Router LLM endpoint | `ROUTER_URL` (from `config.py`) |

### Systemd & Playbooks

- **`deploy_mapper.yml`** — Creates the `raphael` system user (nologin shell), sets up `/opt/raphael-mapper` with a venv, and installs the AST/web contract mapper as a systemd service on `orin-nano`.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`), installs system deps via apt, downloads the Piper ONNX voice model from Hugging Face, and sets up the TTS pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master systemd unit to the target worker node.

All playbooks use `become: true` for privilege escalation and follow a consistent pattern: user creation → directory setup → venv → dependencies → systemd unit.

### Configuration Reference

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint serving `qwen2.5-3b-instruct`. The triage module itself requires no environment variables beyond this single config value.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **LLM** | Large Language Model — an AI model capable of text generation and reasoning. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve accuracy. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **Piper** | A fast, local neural TTS engine that produces speech from ONNX voice models. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and dependencies. |
| **systemd** | The init system and service manager on Linux; manages daemons, startup, and logging. |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks. |
| **`become: true`** | An Ansible directive that escalates privileges (typically to root) for a task. |
| **`@mention`** | A user-typed tag (e.g., `@32b`) that explicitly overrides automatic tier routing. |
| **Waterfall** | A sequential decision pattern where each check is tried in order until one matches. |
| **`temperature: 0.0`** | An LLM parameter that eliminates randomness, producing deterministic output. |
| **`max_tokens`** | Limits the number of tokens (words/fragments) the model can generate in a response. |
| **Fail-safe default** | A fallback behavior ensuring the system produces a safe result even when errors occur. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:09 AM EST.*
