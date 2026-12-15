# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

All three servers expose the standard `/v1/chat/completions` endpoint, making them interchangeable from the caller's perspective. The router (`router_triage.py`) inspects incoming prompts and directs them to the appropriate tier.

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@3b`, `@14b`, `@32b`, `@35b`, `@tactician`, `@strategist`, `@think`), keyword triggers, and character length (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate backend.

**Classification heuristics in detail:**

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | any long prompt | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, health, check, deploy, git, restart, service, gpu | `CODE` |
| Short + no targets | ≤ 4 words, no known hostnames or file extensions | `CHAT` |
| Fallback | 3B model call with `TRIAGE_SYSTEM` prompt | model decides |

If the 3B fallback call times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Model Paths & Aliases

Model identifiers are managed in `config.py` via environment variables with sensible defaults:

| Variable | Default Value |
|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The `MODEL` variable (used by generic callers) defaults to `qwen2.5-coder-14b`, pointing at the Z170N's alias.

### Service Endpoints

All URLs are constructed from environment variables in `config.py`:

| Service | URL Pattern | Default |
|---|---|---|
| Router (Tier-0) | `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| Tier-1 (Z170N) | `Z170N_LLM_URL` | `http://z170n.home` |
| Tier-2 (AGX Orin) | `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| Vision (AGX Orin) | `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |
| STT (orin-nano) | `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS (orin-nano) | `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG (AGX Orin) | `RAG_URL` | `http://agx-orin.home:8002` |
| Mapper (orin-nano) | `MAPPER_URL` | `http://orin-nano.home:8003` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects for additional backends beyond the core three.

### llama-server Flags (Z170N / Tier-1)

The Ansible playbook (`tune-z170n-coder.yml`) configures the Z170N's `llama-server` with these key flags:

- `--n-gpu-layers 99` — offload all layers to the GTX 1080 Ti
- `--ctx-size {{ ctx_size }}` — context window (24,576 tokens per homelab-iac README)
- `--parallel 1` — single concurrent request
- `--jinja` — enable Jinja2 chat template processing
- `--chat-template-file {{ template_path }}` — custom template
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache to fit 11 GB VRAM
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API callers

### AGX Orin / Tier-2 Configuration

Per `profile_infra.yaml`, the AGX Orin runs `llama-server` on port `8080` with the `Qwen4-35B-A3B-UD-IQ4_XS` model (a 2-file GGUF split). It also hosts:

- **Qdrant** vector DB on port `6333` (`qdrant.service`)
- **Raphael RAG** on port `8002` (`raphael-rag.service`)
- **Vision model** on port `8082` (on-demand, `Qwen2.5-VL-7B`)

---

## 3. Deployment & Wiring

### Systemd Service Unit

Each `llama-server` instance runs as a systemd service (`llama-server.service`). The Z170N unit template (from `tune-z170n-coder.yml`) follows this pattern:

```ini
[Unit]
Description=llama-server (Qwen2.5-Coder)

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:45 AM EST.*
