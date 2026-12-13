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

1. **Explicit `@mention` overrides** — `@router` or `@3b` force CHAT; `@14b` or `@tactician` force CODE; `@32b`, `@35b`, `@strategist`, or `@think` force STRATEGY. A prompt ≥ 601 characters also auto-escalates to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `TRIAGE_SYSTEM` | System prompt | Instructs LLM to reply with one word only |
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| `max_tokens` | 6 | Caps LLM output to a single tier word |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5 s | Hard ceiling on triage latency |

### Known Hostnames & File Extensions

The classifier recognises these hostnames as signals that a prompt is infrastructure-related (not casual chat): `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, and `.html` also trigger CODE routing.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed through dedicated Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port | Service |
|----------|-------------|------|---------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | `raphael-mapper` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | — | `raphael-tts` |
| `deploy_ai_master.yml` | (varies) | — | `ai-master` |

### `deploy_mapper.yml` — AST Repo & Web Contract Mapper

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install dir → provisions Python venv → installs mapper dependencies.

### `deploy_raphael_tts_ubuntu.yml` — TTS Server & Pipeline

- **Host:** `thinkpad-p53` (default, overridable via `target_worker`)
- **User:** `maynard` (default, overridable via `ansible_user`)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### `deploy_ai_master.yml`

Deploys the AI master service with a systemd unit file copied to the target host. This is the primary inference endpoint that `ROUTER_URL` points to for LLM fallback classification.

### Router Triage Wiring

The triage module itself is imported directly by the lab-runner pipeline. It reads `ROUTER_URL` from `config.py` and communicates with the local inference server over HTTP POST to `/chat/completions`. No systemd unit is needed for triage itself—it runs in-process. The 2.5-second timeout ensures that even if the inference endpoint is slow or down, the router falls through to its deterministic keyword-based defaults without blocking the user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents from a knowledge base before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used by tools to analyse or transform code programmatically. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware using ONNX models. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models so they can run across different runtimes. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across servers without installing agents. |
| **systemd** | The init system and service manager on Linux; it starts, stops, and monitors background services. |
| **venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **`ROUTER_URL

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:26 AM EST.*
