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
- **LLM fallback** — ambiguous prompts hit the 3B model at `ROUTER_URL` with a strict system prompt demanding a single-word answer.
- **Final default** — if the LLM call times out or fails, the router falls back to STRATEGY if strategy triggers are present, otherwise CODE.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Additional model identifiers:

- `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- `Z170N_MODEL` → `qwen2.5-coder-7b`
- `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

The `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts, allowing dynamic registration of additional inference backends without code changes.

### Hardware Profiles (`profile_infra.yaml`)

Each node is tracked with defined vs. detected state for drift monitoring:

| Node | Hardware | Accelerator |
|------|----------|-------------|
| `orin-nano` | Jetson Nano (aarch64) | Integrated GPU |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K (x86_64) | GTX 1080 Ti (11 GB) |
| `agx-orin` | Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB) |

The Z170N node currently shows **no drift** (defined = detected). The AGX Orin shows **drift present** (defined: active, detected: unreachable), indicating a connectivity or power-state issue at last snapshot.

## 3. Deployment & Wiring

### systemd Service (Z170N — Tier-1)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd unit for the Z170N inference server. Key flags:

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

Notable settings:

- **`--n-gpu-layers 99`** — offload all layers to GPU (1080 Ti has 11 GB VRAM).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit longer contexts in VRAM.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`--parallel 1`** — single-slot inference (no concurrent requests).
- **`--jinja`** — use Jinja2 chat template for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — auto-recovery on crash.

The playbook uses a `notify: Restart llama-server` handler with `daemon_reload: true` to apply config changes without manual intervention.

### Port Map

|

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:30 AM EST.*
