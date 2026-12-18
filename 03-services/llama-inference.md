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

- **`@`-mention overrides** take absolute priority. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (hardware, status, health, scan, check, deploy, git, etc.) route to `CODE`.
- **Short prompts** (≤4 words) with no known target references default to `CHAT`.
- **Fallback**: if all heuristics are inconclusive, the 3B model is queried with a strict single-word classification prompt. If that call fails or times out, the default is `CODE`.

## 2. Configuration & Components

### Endpoint Configuration (`config.py`)

All backend URLs are resolved via environment variables with sensible defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference nodes, each requiring an `id` and `url` key. This allows dynamic scaling without code changes.

### Model Paths

- **Tier-0**: `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` on `orin-nano`
- **Tier-1**: `qwen2.5-coder-7b` (alias) on `maynard-Z170N-Gaming-5`
- **Tier-2**: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `agx-orin`

### Infrastructure Profile (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

| Node | Role | Key Services | Drift |
|------|------|--------------|-------|
| `orin-nano` | Tier-0 triage | llama-server, STT, TTS | tracked |
| `maynard-Z170N-Gaming-5` | Tier-1 tactician | llama-server (`:8080`) | none |
| `agx-orin` | Tier-2 strategist | llama-server (`:8080`), qdrant (`:6333`), raphael-rag (`:8002`) | present |

`agx-orin` currently shows drift: its status is `defined: active` but `detected: unreachable`. The loaded model on `:8080` is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS`.

## 3. Deployment & Wiring

### systemd Service Unit (Tier-1 Example)

The `z170n.yml` Ansible playbook deploys `llama-server` as a systemd service. The unit template from `tune-z170n-coder.yml` shows the canonical pattern:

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

Key flags explained:

- **`--n-gpu-layers 99`**: Offload all layers to GPU (effectively unlimited).
- **`--ctx-size`**: Context window size (24,576 tokens per the homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: Quantized KV cache at 8-bit to reduce VRAM pressure.
- **`-fa on`**: Enable Flash Attention for faster inference.
- **`--parallel 1`**: Single concurrent request to avoid memory contention.
- **`--jinja`**: Use Jinja2 chat template for proper message formatting.
-

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:43 AM EST.*
