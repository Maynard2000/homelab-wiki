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

**Classification heuristics (in priority order):**

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@`-mention match | Direct tier |
| 2 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 3 | ≤4 words, no known targets | `CHAT` |
| 4 | Tool keywords (status, deploy, git…) | `CODE` |
| 5 | 3B model fallback call | Model decides |
| 6 | Default fallback | `CODE` |

### Additional Services on `agx-orin`

Beyond the primary inference port, `agx-orin` also hosts:

- **RAG service** (`raphael-rag`) on port `8002`
- **Qdrant vector DB** on port `6333`
- **Vision model** (on-demand, port `8082`) — `Qwen2.5-VL-7B` via systemd socket activation

## 2. Configuration & Components

### `config.py` — Central Endpoint Registry

All service URLs are defined in `config.py` with environment variable overrides via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable:

- `ORIN_NANO_MODEL`: `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- `Z170N_MODEL`: `qwen2.5-coder-7b`
- `ORIN_MODEL`: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### `profile_infra.yaml` — Infrastructure State

The profile tracks each node's defined roles, services, and drift status. Key observations:

- **`agx-orin`**: Currently reports `drift: present` (defined `active`, detected `unreachable`). Loaded model confirmed as `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`**: No drift. Running `qwen2.5-coder-7b` on port `8080`.
- **`orin-nano`**: Registered, hosts router and edge services.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service with these key flags:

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
Restart=always
RestartSec=5
```

**Key flags explained:**

| Flag | Value | Effect |
|------|-------|--------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24576` | 24K token context window |
| `--cache-type-k/v` | `q8_0` | Quantized KV cache (saves VRAM) |
| `-fa on` | enabled | Flash Attention for speed |
| `--parallel` | `1` | Single concurrent request |
| `--jinja` | enabled | Use Jinja chat template |

The service uses `Restart=always` with a 5-second delay, ensuring resilience. The playbook includes a handler (`Restart llama-server`) that triggers `daemon_reload` and restart on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `z170n` | `8080

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:56 PM EST.*
