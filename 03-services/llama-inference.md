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

- **`@`-mention overrides** — explicit routing: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt CHAT gate** — prompts ≤4 words with no known target names default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `wiki`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to CODE.

## 2. Configuration & Components

### Service Configuration (`config.py`)

All endpoint URLs and model paths are centralized in `config.py` with environment-variable overrides via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable: `ORIN_NANO_MODEL` points to the Qwen2.5-3B GGUF, `Z170N_MODEL` to `qwen2.5-coder-7b`, and `ORIN_MODEL` to the Qwen4-35B-A3B UD-IQ4_XS GGUF. An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Hardware & Model Details

| Host | Hardware | VRAM / RAM |
|------|----------|------------|
| `orin-nano` | Jetson Nano (aarch64) | Unified RAM |
| `maynard-Z170N-Gaming-5` | i7-6700K + GTX 1080 Ti | 11 GB VRAM |
| `agx-orin` | Jetson AGX Orin (aarch64) | 32 GB Unified |

The Z170N runs `Qwen2.5-Coder-14B-Instruct` per the homelab-iac README (with `24,576` context, `q8_0` KV cache) for rapid coding and tool-calling loops. The AGX Orin runs `Qwen2.5-32B-Instruct` (also `24,576` ctx, `q8_0` KV cache, Flash Attention, `--parallel 1`) for complex architecture and root-cause diagnostics. The `profile_infra.yaml` confirms the Z170N currently has `qwen2.5-coder-7b` loaded on `:8080` with no drift.

### Role Definitions (`profile_infra.yaml`)

Each node declares defined roles, detected roles, and future plans:

- **`agx-orin`** — defined: `tier-2-deep-strategist`, `edge-ai-worker`; future: `vision-inference`, `ml-offload`.
- **`maynard-Z170N-Gaming-5`** — defined & detected: `tier-1-fast-tactician`, `bare-metal-inference`; future: `code-scout`.
- **`orin-nano`** — registered, hosts the router and auxiliary services (STT, TTS, mapper).

## 3. Deployment & Wiring

### systemd Service (Z170N Playbook)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd unit for the Z170N inference server:

```ini
[Service]
Type=simple
User={{ service_user }}
ExecStart={{ llama_bin }} \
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
Restart=always
RestartSec=5
```

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k q8_0

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:52 PM EST.*
