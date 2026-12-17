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
- **Strategy keyword triggers** — `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool/code triggers** — `hardware`, `ram`, `status`, `health`, `restart`, `deploy`, `git`, `service`, `gpu`, `log`, `wiki`, `rag`, and similar operational terms.
- **Short-prompt fallback** — prompts ≤4 words with no known target keywords default to CHAT.
- **LLM fallback** — if heuristics are inconclusive, the 3B model is queried with a strict single-word system prompt. If the LLM call times out or fails, the default is CODE (unless strategy triggers are present, in which case STRATEGY).

### Additional Services on Tier Hosts

Beyond the primary LLM endpoints, each node runs supporting services:

| Host | Service | Port | Purpose |
|------|---------|------|---------|
| `orin-nano` | STT | `8001` | Speech-to-text |
| `orin-nano` | TTS | `8880` | Text-to-speech |
| `orin-nano` | Mapper | `8003` | Node mapper |
| `agx-orin` | RAG | `8002` | Raphael RAG service |
| `agx-orin` | Qdrant | `6333` | Vector database |
| `agx-orin` | Vision | `8082` | On-demand Qwen2.5-VL-7B |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoint URLs and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `LLM_MODEL` | `qwen2.5-coder-14b` | Default model alias |

Model identifiers are set per-node:

- **`ORIN_NANO_MODEL`** — `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **`Z170N_MODEL`** — `qwen2.5-coder-7b`
- **`ORIN_MODEL`** — `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects, allowing dynamic registration of additional inference backends without code changes.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node. Key observations:

- **`maynard-Z170N-Gaming-5`** — Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM). Runs `qwen2.5-coder-7b` on port `8080`. Drift: **none**.
- **`agx-orin`** — NVIDIA Jetson AGX Orin (32 GB unified RAM). Runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`. Drift: **present** (currently unreachable).
- **`orin-nano`** — Jetson Orin Nano. Runs the triage router on port `8085` plus STT/TTS/Mapper services.

## 3. Deployment & Wiring

### systemd Service Unit (Tier-1 Example)

The `llama-server` on `maynard-Z170N-Gaming-5` is managed via a systemd unit deployed by the Ansible playbook `tune-z170n-coder.yml`:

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

- **`--n-gpu-layers 9

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:09 PM EST.*
