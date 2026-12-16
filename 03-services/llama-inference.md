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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` → CODE.
- **Short-prompt fallback** — ≤4 words with no known target → CHAT.
- **LLM fallback** — ambiguous prompts sent to the 3B model with a strict single-word system prompt.
- **Default** — if all else fails, defaults to STRATEGY if strategy triggers match, otherwise CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables (`config.py`)

All endpoints and model identifiers are driven by environment variables with sensible defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model endpoint |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). The `agx-orin` node also runs `raphael-rag` (port `8002`) and `qdrant` (port `6333`) for vector search.

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file tracks defined vs. detected state for each node, including drift detection. Key observations:

- **`agx-orin`** — currently shows drift: status is `defined: active` but `detected: unreachable`. Loaded model confirmed as `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`.
- **`maynard-Z170N-Gaming-5`** — no drift. Running `qwen2.5-coder-7b` on port `8080`, matching defined state.
- **`orin-nano`** — registered and active, serving as the edge gateway and router host.

## 3. Deployment & Wiring

### systemd Service (Tier-1 / Z170N)

The Z170N coder server is managed via an Ansible playbook (`tune-z170n-coder.yml`) that deploys a systemd unit:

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

[Install]
WantedBy=multi-user.target
```

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (the 1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — context window size (24,576 tokens per the homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to reduce VRAM usage.
- **`-fa on`** — enable Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request (VRAM-constrained).
- **`--jinja`** — use Jinja2 chat template for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — auto-restart on crash with 5-second cooldown.

The playbook uses a handler (`Restart llama-server`) that triggers `daemon_reload` and `state: restarted` whenever the unit file changes.

### Port Map

| Host | Port | Service

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:08 AM EST.*
