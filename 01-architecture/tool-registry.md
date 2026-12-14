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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, `log`, and `inventory` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **Timeout cap**: The LLM fallback call uses a 2.5-second timeout to prevent blocking.
- **Token cap**: Only 6 tokens are requested from the triage model—enough for a single-word classification.
- **Deterministic temperature**: Set to `0.0` to eliminate randomness in classification.
- **Prompt truncation**: User prompts are capped at 500 characters for the LLM call to bound inference cost.
- **Default-to-CODE**: If all else fails, CODE is the safe default since it's the most general-purpose tier.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |
| AI Master | (per playbook) | — |

## Deployment & Wiring

### Ansible Playbooks

Three primary playbooks manage Raphael service deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service (`raphael-mapper`) on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python tooling. Downloads the Piper voice model (`en_US-amy-medium`) from Hugging Face and sets up `/opt/raphael-tts` and `/opt/piper`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (LLM) | (via `ROUTER_URL`) | HTTP |

### Systemd

Services run under dedicated system users with `/usr/sbin/nologin` shells. The AST Mapper installs to `/opt/raphael-mapper` with a venv at `/opt/raphael-mapper/venv`. The TTS server uses `/opt/raphael-tts` with the `maynard` user by default.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM context before generation. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5, 14B, 32B variants). |
| **CHAT tier** | The lightest routing tier for conversational, low-complexity prompts handled by a small/fast model. |
| **CODE tier** | Mid-weight tier for tool lookups, file operations, and single-file scripting tasks. |
| **STRATEGY tier** | Heavyweight tier for architecture decisions, multi-file refactors, and system-level planning. |
| **Guardrails** | Constraints (timeouts, token caps, defaults) that prevent runaway or ambiguous routing. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **Piper** | A fast, local neural TTS engine used for voice synthesis in the homelab. |
| **Waterfall** | A sequential decision pattern where each check is tried in order until one matches. |
| **`ROUTER_URL`** | The base URL of the local inference endpoint used for LLM fallback classification. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:25 AM EST.*
