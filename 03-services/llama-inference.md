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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **Length threshold** — prompts ≥601 characters auto-escalate to STRATEGY.
- **3B model fallback** — if none of the above match, the prompt is sent to the 3B model on `orin-nano:8085` with a strict system prompt requesting a single-word classification. If the model call times out or fails, the default is CODE.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep strategist |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast tactician |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` on `orin-nano`
- **Tier-1:** `qwen2.5-coder-7b` (alias) on `maynard-Z170N-Gaming-5`
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `agx-orin`

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional `{id, url}` objects for dynamic node registration.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node, including drift detection. Key observations:

- **`agx-orin`** — currently shows drift: status is `defined: active` but `detected: unreachable`. Loaded model on `:8080` is `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`** — no drift. Running `qwen2.5-coder-7b` on `:8080`. Hardware: Intel i7-6700K + NVIDIA GTX 1080 Ti.
- **`orin-nano`** — registered and active, serving as the edge/gateway node.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `tune-z170n-coder.yml` Ansible playbook manages the llama-server systemd unit on `maynard-Z170N-Gaming-5`:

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

Key flags:

- **`--n-gpu-layers 99`** — offload all layers to GPU (GTX 1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — context window (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to reduce VRAM usage.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`--parallel 1`** — single concurrent request (VRAM-constrained).
- **`--jinja`** — Jinja2 chat template support

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:04 PM EST.*
