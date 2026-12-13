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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately classify as STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` classify as CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **Token cap** — `max_tokens: 6` ensures the triage model cannot generate verbose output.
- **Temperature 0.0** — Deterministic classification; no randomness.
- **Timeout 2.5 s** — Hard ceiling on inference latency; prevents blocking the pipeline.
- **Default-to-CODE** — If everything fails, the safest productive tier (CODE) is chosen over CHAT or STRATEGY.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS (Piper) | `thinkpad-p53` | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under the `raphael` system user at `/opt/raphael-mapper` on `orin-nano`, listening on port **8003**. It uses a dedicated Python venv and runs with `/usr/sbin/nologin` shell for security.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) at `/opt/raphael-tts` and `/opt/piper`.

## Deployment & Wiring

### Ports & Endpoints

| Component | Port | Protocol |
|-----------|------|----------|
| Router Triage (LLM call) | via `ROUTER_URL` | HTTP POST |
| Raphael AST Mapper | 8003 | HTTP |
| TTS Server | default Piper port | HTTP |

### Systemd & Ansible Playbooks

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user, sets up `/opt/raphael-mapper` with a venv, and installs a systemd unit for `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (or `target_worker` override), installs system dependencies via `apt`, downloads the ONNX voice model from Hugging Face, and configures the Piper TTS pipeline.
- **`deploy_ai_master.yml`** — Deploys the AI master service with its systemd unit file.

All playbooks use `become: true` for privilege escalation and follow the pattern of system user → directory → venv → dependencies → systemd unit.

### Router URL Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint (e.g., an Ollama or vLLM server). The triage module makes a single `POST` to `{ROUTER_URL}/chat/completions` using the OpenAI-compatible API format.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) that handle classified prompts. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for the Piper TTS voice model. |
| **Piper** | A fast, local text-to-speech engine that uses ONNX models for voice synthesis. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents/context into an LLM prompt before generation. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **`become: true`** | An Ansible directive meaning "run this task with elevated (root) privileges." |
| **`ROUTER_URL`** | The base URL of the local LLM inference server used by the triage classifier. |
| **Tier** | A routing classification (CHAT, CODE, STRATEGY) determining which model and toolchain handles a request. |
| **Guardrails** | Safety constraints (token caps, timeouts, deterministic settings) that prevent runaway or ambiguous behavior. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:52 PM EST.*
