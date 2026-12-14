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
6. **Default fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **No external HTTP calls** — Only `urllib.request` to the local inference endpoint. No cloud APIs.
- **Prompt truncation** — User prompts are capped at 500 characters for the LLM fallback to bound token usage.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model returns a single word with no hallucination.
- **Graceful degradation** — Any exception in the LLM call is silently caught; the function falls through to keyword-based defaults.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS (Piper) | `thinkpad-p53` | — |
| AI Master | (per playbook) | — |

The AST Mapper runs under a dedicated system user `raphael` with a Python venv at `/opt/raphael-mapper`. The TTS pipeline uses the `en_US-amy-medium` Piper voice model, installed at `/opt/piper` with dependencies including `ffmpeg`, `yt-dlp`, and `espeak-ng`.

## Deployment & Wiring

### Ansible Playbooks

Deployment is fully automated via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates the `raphael` system user (`/usr/sbin/nologin`, no home), sets up `/opt/raphael-mapper` with a venv, and installs the mapper package. Service listens on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable). Installs system deps via `apt`, downloads the ONNX voice model from HuggingFace, and sets up the Piper TTS pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each Raphael service is managed as a systemd unit. The AI Master playbook copies a unit file to the appropriate systemd directory. The mapper service runs as the `raphael` system user with `become: true` for privilege escalation during install.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| AST Mapper | 8003 | HTTP |
| Router Triage | (via `ROUTER_URL`) | HTTP |

The router triage module reads its inference endpoint from `config.ROUTER_URL`, keeping the URL configurable without code changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into a prompt to ground the model's response in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware using ONNX models. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on most Linux distributions; manages startup, shutdown, and lifecycle of daemons. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines over SSH. |
| **`@mention`** | A routing override syntax where a user prefixes a prompt with `@tiername` to force a specific routing tier. |
| **triage** | The process of quickly classifying an incoming request to determine how and where it should be handled. |
| **`ROUTER_URL`** | A configuration variable pointing to the local LLM inference endpoint used by the triage fallback. |
| **waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **`temperature: 0.0`** | An LLM parameter that eliminates randomness, producing deterministic output—ideal for classification tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:02 AM EST.*
