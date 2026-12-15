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
| Length ≥ 601 chars | Any long prompt | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, health, deploy, git, restart, service, gpu, log, rag, wiki | `CODE` |
| Short + no targets | ≤ 4 words, no known hostnames or file extensions | `CHAT` |
| Fallback | All above miss → 3B model call | Model decides |

If the 3B fallback call times out or fails, the router defaults to `STRATEGY` if strategy triggers are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are managed through `config.py` with `.env` overrides:

| Variable | Default Value | Purpose |
|---|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coder model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs are also defined: `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), `RAG_URL` (`:8002` on `agx-orin`), and `MAPPER_URL` (`:8003` on `orin-nano`).

### llama-server Flags (Tier-1 Reference)

The Ansible playbook `tune-z170n-coder.yml` reveals the canonical `llama-server` invocation pattern:

```
llama-server \
  -m {{ model_path }} \
  --host {{ bind_host }} \
  --port {{ bind_port }} \
  --n-gpu-layers 99 \
  --ctx-size {{ ctx_size }} \
  --parallel 1 \
  --jinja \
  --chat-template-file {{ template_path }} \
  --cache-type-k q8_0 \
  --cache-type-v q8_0 \
  -fa on \
  --alias qwen2.5-coder-14b
```

Key flags explained:

- **`--n-gpu-layers 99`** — Offload all layers to GPU (99 is effectively "all").
- **`--ctx-size`** — Context window size (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — 8-bit quantized KV cache to reduce VRAM pressure.
- **`-fa on`** — Enable Flash Attention for faster inference.
- **`--parallel 1`** — Single concurrent request (no batching).
- **`--jinja`** — Use Jinja2 chat template for proper message formatting.

### Profile Infrastructure (`profile_infra.yaml`)

The `profile_infra.yaml` file tracks defined vs. detected state for each node. Current drift status:

| Node | Defined State | Detected State | Drift |
|---|---|---|---|
| `agx-orin` | active | unreachable | present |
| `maynard-Z170N-Gaming-5` | active | active | none |
| `orin-nano` | active | active | none |

`agx-orin` currently shows drift—defined as active but detected as unreachable. Its loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS` on `:8080`.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|---|---|---|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:04 PM EST.*
