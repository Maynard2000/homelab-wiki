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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **Local model fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On timeout or exception, the function re-checks strategy triggers and defaults to CODE.

### Guardrails

- **No external HTTP calls** — Only `urllib.request` to the local inference endpoint; no cloud APIs.
- **Deterministic temperature** — The triage model runs at `temperature: 0.0` to eliminate randomness.
- **Timeout ceiling** — The fallback model call has a hard 2.5-second timeout.
- **Prompt truncation** — Input is capped at 500 characters for the model call to bound latency.
- **Single-word output** — The triage system prompt instructs the model to reply with only one word, minimizing token generation.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | default |
| AI Master | (per playbook) | systemd-managed |

## Deployment & Wiring

### Ansible Playbooks

Three key playbooks manage Raphael service deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the AST/Web Contract Mapper. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, managing it as a persistent background service.

### Systemd Integration

Services are managed via systemd units deployed by Ansible's `ansible.builtin.copy` module. Each service runs under a dedicated system user with no login shell, following least-privilege principles. The AI Master unit ensures the core inference orchestrator starts on boot and restarts on failure.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| AST Mapper | 8003 | HTTP |
| TTS Server | (Piper default) | HTTP |
| Router Inference | `ROUTER_URL` | HTTP (local) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the model's context before generation, improving factual accuracy. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping relationships between files. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. Raphael uses the Piper engine for this. |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware. Raphael uses the `en_US-amy-medium` voice model. |
| **vvenv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux. It handles starting, stopping, and monitoring daemons. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across servers without agents. |
| **`ROUTER_URL`** | The base URL of the local inference endpoint (e.g., an Ollama or vLLM server) that the triage classifier queries for ambiguous prompts. |
| **Tier** | A routing classification (CHAT, CODE, STRATEGY) that determines which model and toolchain handles a request. |
| **Guardrail** | A constraint or safety rule that limits what a component can do—e.g., timeout ceilings, temperature settings, or blocked external calls. |
| **Waterfall** | A sequential decision pattern where each rule is checked in order; the first match wins, and later rules are skipped. |
| **`@mention`** | An explicit user override in the prompt (e.g., `@32b`) that forces a specific routing tier regardless of content analysis. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:40 AM EST.*
