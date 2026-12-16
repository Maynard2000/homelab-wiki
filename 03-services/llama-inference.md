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
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Short-prompt CHAT rule** — prompts ≤4 words with no known target host or file extension default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `wiki`, `rag` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All backend URLs and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable: `ORIN_NANO_MODEL` points to a GGUF path for the 3B model, `Z170N_MODEL` defaults to `qwen2.5-coder-7b`, and `ORIN_MODEL` references the multi-part `Qwen4-35B-A3B-UD-IQ4_XS` GGUF split across two files.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks each node's defined roles, services, and drift status:

- **`agx-orin`** — defined roles: `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `qdrant` (`:6333`), `raphael-rag` (`:8002`). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`. Current drift: **present** (detected as unreachable).
- **`maynard-Z170N-Gaming-5`** — defined role: `tier-1-fast-tactician`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`). Loaded model: `qwen2.5-coder-7b`. Drift: **none**.
- **`orin-nano`** — registered, hosts the router and auxiliary services (STT, TTS, mapper).

### Additional LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` parses the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference endpoints without code changes.

## 3. Deployment & Wiring

### systemd Service (Tier-1 / Z170N)

The Ansible playbook `tune-z170n-coder.yml` manages the `llama-server` systemd unit on the Z170N box. Key flags from the template:

```ini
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
```

Notable settings:

- **`--n-gpu-layers 99`** — offload all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit context within VRAM.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`--parallel 1`** — single-slot inference to maximize per-request throughput.
- **`--jinja`** — use Jinja2 chat template for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — auto-recovery with 5-second backoff.

The playbook uses a handler (`Restart llama-server`) that triggers `

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:51 AM EST.*
