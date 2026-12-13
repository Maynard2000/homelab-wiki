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
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the strategy keyword list is re-checked; if nothing matches, the prompt defaults to CODE.

### Guardrails

- **Prompt truncation** — User input is capped at 500 characters for the LLM call to bound latency and token cost.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model returns a single word with no hallucination.
- **Timeout ceiling** — The `urllib` request uses a 2.5-second timeout; any exception falls through to the keyword-based fallback, preventing a hung inference server from blocking the pipeline.
- **Single-tier guarantee** — The system prompt instructs the model to reply with *only* one word (`CHAT`, `CODE`, or `STRATEGY`), and the parser scans for the first matching tier in the response.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS (Piper) | `thinkpad-p53` | — |
| AI Master | (systemd unit) | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a system user `raphael` under `/opt/raphael-mapper` with its own Python venv, exposed on port **8003**. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model `en_US-amy-medium` under `/opt/raphael-tts`.

## Deployment & Wiring

### Ports & Endpoints

| Component | Port | Protocol |
|-----------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router LLM endpoint | (via `ROUTER_URL`) | HTTP |

### Systemd & Playbooks

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user (`raphael`, shell `/usr/sbin/nologin`), sets up `/opt/raphael-mapper` with a Python venv, and installs the mapper package. Runs as a systemd service named `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` by default. Installs system dependencies (`ffmpeg`, `yt-dlp`, `python3-venv`, `espeak-ng`, `curl`), downloads the Piper ONNX voice model from Hugging Face, and configures the TTS pipeline under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied to the target host.

### Router Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference server's OpenAI-compatible `/chat/completions` endpoint. No external API keys or cloud dependencies are required—the triage model runs entirely on local hardware.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **LLM** | Large Language Model — a neural network trained on text that can generate and classify language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local text-to-speech engine that uses ONNX models to synthesize speech. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to ground its responses. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **Venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **Waterfall** | A sequential decision pattern where each check is tried in order; the first match wins. |
| **Guardrail** | A constraint or safety mechanism that prevents a system from taking unintended actions (e.g., prompt truncation, timeout ceilings). |
| **Systemd** | The init system and service manager on Linux; manages how background services start, stop, and restart. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines. |
| **`ROUTER_URL`** | The base URL of the local LLM inference server used by the triage classifier. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:29 AM EST.*
