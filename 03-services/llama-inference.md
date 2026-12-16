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

- **`@`-mention overrides** — explicit user intent always wins. `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to CODE.
- **Short-prompt fallback** — ≤4 words with no known target names → CHAT.
- **LLM fallback** — if heuristics are inconclusive, the 3B model is queried with a strict single-word system prompt. If it times out or fails, the default is CODE (with a secondary strategy-keyword check).

### Supporting Services on `agx-orin`

Beyond the Tier-2 LLM, `agx-orin` hosts:

| Service | Port | Unit |
|---------|------|------|
| llama-server (Tier-2) | `8080` | `llama-server.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| Qdrant vector DB | `6333` | `qdrant.service` |
| Vision (on-demand) | `8082` | socket-activated |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All host/model/port bindings are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1` / `8080` | Primary LLM endpoint |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable: `ORIN_NANO_MODEL` points to the Qwen2.5-3B GGUF, `Z170N_MODEL` to `qwen2.5-coder-7b`, and `ORIN_MODEL` to the Qwen4-35B-A3B UD-IQ4_XS split GGUF.

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects, allowing dynamic registration of additional inference endpoints without code changes.

### llama-server Flags (Tier-1 systemd unit)

The Ansible playbook (`tune-z170n-coder.yml`) deploys the Tier-1 service with these key flags:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}  # context window (24,576 tokens)
--parallel 1             # single concurrent request
--jinja                  # Jinja2 chat template
--cache-type-k q8_0      # 8-bit KV cache (keys)
--cache-type-v q8_0      # 8-bit KV cache (values)
-fa on                   # Flash Attention enabled
--alias qwen2.5-coder-14b
```

The `q8_0` KV cache quantization halves memory vs. `f16`, critical on the 1080 Ti's 11 GB VRAM. Flash Attention further reduces memory pressure during long contexts.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

- **`agx-orin`** — roles: `tier-2-deep-strategist`, `edge-ai-worker`. Drift: `present` (currently unreachable but defined active). Loaded model: Qwen4-35B-A3B-UD-IQ4_XS.
- **`maynard-Z170N-Gaming-5`** — roles: `tier-1-fast-tactician`, `bare-metal-inference`. Drift: `none`. Running `qwen2.5-coder-7b` on port `8080`.
- **`orin-nano`** — registered, hosts the router and edge services.

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:51 PM EST.*
