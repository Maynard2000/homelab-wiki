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
2. **Strategy keyword triggers** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, and *systemd* immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *rag*, *wiki*, *service*, *gpu*, and *restart* route to CODE.
5. **Local model fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the strategy triggers are re-checked; if none match, the default is CODE.

### Key Configuration Values

| Setting | Value / Source |
|---------|---------------|
| `ROUTER_URL` | Imported from `config.py` |
| Triage model | `qwen2.5-3b-instruct` |
| Timeout | 2.5 seconds |
| Max tokens (triage) | 6 |
| Prompt truncation | 500 chars to model |

### Known Host Targets

The triage recognizes these hostnames/aliases as signals for CODE-tier routing: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael Mapper Service (`deploy_mapper.yml`)

The Raphael AST Repo & Web Contract Mapper deploys to `orin-nano` on port **8003** as a systemd-managed service.

| Item | Detail |
|------|--------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | 8003 |
| Runtime | Python venv under service user |

The playbook creates the system user, install directory, Python virtual environment, and installs mapper dependencies.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

The Text-to-Speech pipeline deploys to a configurable Ubuntu compute node (default: `thinkpad-p53`).

| Item | Detail |
|------|--------|
| Host | `thinkpad-p53` (default) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| Dependencies | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system packages via apt, sets up the Piper TTS engine, and downloads the ONNX voice model from Hugging Face.

### AI Master Deployment (`deploy_ai_master.yml`)

The core AI master service deploys with a systemd unit file, ensuring the inference endpoint that serves as the triage fallback is available at boot.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Triage endpoint | Local inference | Via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into a prompt so the model can answer with up-to-date or domain-specific knowledge. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **triage** | Rapidly classifying or sorting incoming requests to determine priority or routing path. |
| **`@mention`** | A user-typed tag (e.g., `@32b`) that explicitly overrides automatic routing and forces a specific tier or model. |
| **Ansible playbook** | A YAML file defining automated tasks for configuring and deploying software across servers. |
| **`ROUTER_URL`** | The network address of the local inference API endpoint used as the triage fallback classifier. |
| **`max_tokens`** | The upper limit on how many tokens (word-pieces) the model may generate in a single response. |
| **`temperature: 0.0`** | A decoding setting that makes the model fully deterministic—same input always produces same output. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:33 AM EST.*
