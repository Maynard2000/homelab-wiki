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
- **Short-prompt heuristic** — ≤4 words with no known target names → CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`, `log` → CODE.
- **Fallback** — if the 3B model call fails or times out, the router defaults to STRATEGY if strategy triggers are present, otherwise CODE.

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N playbook (`tune-z170n-coder.yml`) illustrates the canonical service template:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--ctx-size` sets context window (24,576 tokens per `homelab-iac/README.md`), `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests.

### Python Config (`config.py`)

The `config.py` module centralizes all endpoint URLs and model paths via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable: `ORIN_NANO_MODEL` defaults to `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`, `Z170N_MODEL` to `qwen2.5-coder-7b`, and `ORIN_MODEL` to the multi-part `Qwen4-35B-A3B-UD-IQ4_XS` GGUF. An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks each node's defined vs. detected state and drift. Current status:

| Node | Role | Drift | Loaded Model |
|------|------|-------|-------------|
| `orin-nano` | Tier-0 router | — | Qwen2.5-3B-Instruct |
| `maynard-Z170N-Gaming-5` | Tier-1 tactician | none | qwen2.5-coder-7b |
| `agx-orin` | Tier-2 strategist | present | Qwen4-35B-A3B-UD-IQ4_XS |

`agx-orin` shows drift (defined `active`, detected `unreachable`), indicating it may be offline or network-disconnected at snapshot time.

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | llama-server (Tier-1) |
| `agx-orin` | `8080` | llama-server (Tier-2) |
| `agx

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:29 AM EST.*
