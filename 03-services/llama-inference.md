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
- **Short-prompt CHAT** — prompts ≤4 words with no known infrastructure targets default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to CODE.

### Supporting Services

The `config.py` module also defines endpoints for adjacent services that complement inference:

| Service | Host | Port |
|---------|------|------|
| Vision (Qwen2.5-VL-7B) | `agx-orin` | `8082` |
| STT (speech-to-text) | `orin-nano` | `8001` |
| TTS (text-to-speech) | `orin-nano` | `8880` |
| RAG (retrieval) | `agx-orin` | `8002` |
| Mapper | `orin-nano` | `8003` |

An `EXTRA_LLM_NODES` environment variable allows dynamic registration of additional inference endpoints via a JSON list of `{id, url}` objects.

---

## 2. Configuration & Components

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM). The `profile_infra.yaml` confirms it serves `qwen2.5-coder-7b` on port `8080` with no drift between defined and detected state.

The Ansible playbook (`tune-z170n-coder.yml`) manages the systemd unit with these key flags:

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

Key configuration choices:

- **`--n-gpu-layers 99`** — offloads all layers to GPU (the 1080 Ti handles the 7B model entirely).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — 8-bit quantized KV cache to conserve VRAM.
- **`-fa on`** — enables Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request to avoid VRAM contention.
- **`--jinja`** — uses Jinja2 chat templates for structured prompt formatting.

The `z170n.yml` playbook also deploys a similar unit with `--n-gpu-layers 99` and templated context size.

### Tier-2: AGX Orin Deep Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`. The `profile_infra.yaml` shows it also hosts Qdrant (`:6333`) and the RAG service (`:8002`). A vision model (`Qwen2.5-VL-7B` on `:8082`) is configured as on-demand via systemd socket activation.

### Tier-0: Orin Nano Router

The `orin-nano` runs the 3B triage model on port `8085` and also hosts STT (`:8001`), TTS (`:8880`), and the mapper service (`:8003`). It acts as the gateway node for the inference pipeline.

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default |
|----------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |

---

## 3. Deployment & Wiring

### Systemd Units

Each tier runs as a systemd service (`llama-server.service`) with `Restart=always` and `RestartSec=5`. The playbook uses a handler pattern:

```yaml

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:34 AM EST.*
