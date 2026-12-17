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

- **`@`-mentions** provide hard overrides: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (e.g., `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`) route to CODE.
- **Short prompts** (≤4 words) with no known target keywords default to CHAT.
- **Fallback**: if the 3B model call fails or times out, the router re-checks strategy triggers and defaults to CODE.

## 2. Configuration & Components

### Model Configuration (`config.py`)

All model paths, hosts, and ports are centralized in `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs are also defined: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001` on `orin-nano`), `TTS_URL` (port `8880` on `orin-nano`), `RAG_URL` (port `8002` on `agx-orin`), and `MAPPER_URL` (port `8003` on `orin-nano`). An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file declares the defined state of each node. Key services per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | raphael-rag | `8002` | `raphael-rag.service` |
| `agx-orin` | qdrant | `6333` | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` | `llama-server.service` |

The profile tracks **drift** between defined and detected states. For example, `agx-orin` shows drift (`defined: active`, `detected: unreachable`), while `maynard-Z170N-Gaming-5` reports no drift.

## 3. Deployment & Wiring

### systemd Service (Tier-1: Z170N)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` systemd unit. Key flags from the template:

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

- **`--n-gpu-layers 99`**: offloads all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- **`--ctx-size`**: set via Jinja variable; the homelab-iac README documents `24,576` context for the 1080 Ti.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: quantized KV cache to reduce VRAM consumption.
- **`-fa on`**: enables Flash Attention for faster inference.
- **`--parallel 1`**: single-slot inference to maximize per-request throughput.
- **`Restart=always` / `RestartSec=5`**: automatic recovery with a 5-second cooldown.

The playbook uses a handler (`Restart llama-server`) that triggers `daemon_reload` and `state: restarted` whenever the unit file changes.

### Port Map

| Host | Port | Service

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:43 PM EST.*
