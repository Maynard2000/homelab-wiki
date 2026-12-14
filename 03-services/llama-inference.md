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

- **`@`-mention overrides** — explicit user intent always wins. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` escalate to `STRATEGY`.
- **Chat short-circuit** — prompts ≤4 words with no known target references (hostnames, file extensions) default to `CHAT`.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `wiki`, `rag` route to `CODE`.
- **Fallback** — if all heuristics are inconclusive, the 3B model is queried with a strict system prompt requiring a single-word answer (`CHAT`, `CODE`, or `STRATEGY`). If the model call times out or fails, the default is `CODE`.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model identifiers are also configurable:

- **Tier-0:** `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `Z170N_MODEL` → `qwen2.5-coder-7b` (alias reported by llama-server)
- **Tier-2:** `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` objects, allowing dynamic backend registration without code changes.

### Hardware & Model Details

| Host | Hardware | Key Spec |
|------|----------|----------|
| `orin-nano` | Jetson Nano (aarch64) | Lightweight edge inference |
| `maynard-Z170N-Gaming-5` | i7-6700K + GTX 1080 Ti | 11 GB VRAM, ~484 GB/s |
| `agx-orin` | Jetson AGX Orin (aarch64) | 32 GB unified RAM |

The Z170N runs `Qwen2.5-Coder-14B-Instruct` at `:8080` with 24,576 context and `q8_0` KV cache for rapid coding and tool-calling loops. The AGX Orin runs `Qwen2.5-32B-Instruct` at `:8080` with the same context and cache settings, plus Flash Attention and `--parallel 1` for complex architecture and root-cause diagnostics.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The `llama-server` process is managed by a systemd unit deployed via the `tune-z170n-coder.yml` Ansible playbook. Key flags:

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

- **`--n-gpu-layers 99`** offloads all layers to GPU.
- **`--jinja`** enables Jinja2 chat template rendering.
- **`--cache-type-k/v q8_0`** quantizes KV cache to 8-bit for memory savings.
- **`-fa on`** enables Flash Attention for faster inference.
- **`Restart=always`** with a 5-second delay ensures resilience.

The playbook uses a `notify: Restart llama-server` handler with `daemon_reload: true` to

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:20 AM EST.*
