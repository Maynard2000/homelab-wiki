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

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | — | `STRATEGY` |
| Strategy keywords | architect, refactor, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, deploy, git, rag | `CODE` |
| Short + no targets | ≤ 4 words, no known hostnames | `CHAT` |
| Fallback | 3B model single-word classification | varies |

If the 3B fallback times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service URLs configured in `config.py`:

| Service | URL |
|---|---|
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT (speech-to-text) | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS (text-to-speech) | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |
| Mapper | `http://orin-nano.home:8003` |

The `get_extra_llm_nodes()` function parses an `EXTRA_LLM_NODES` JSON environment variable, allowing dynamic addition of inference nodes at runtime without config changes.

### Hardware Profiles (`profile_infra.yaml`)

Each node's inference role is declared in `profile_infra.yaml` with defined, detected, and future states:

| Node | Defined Role | Detected Role | Drift |
|---|---|---|---|
| `orin-nano` | tier-0-router | tier-0-router | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | tier-1-fast-tactician | none |
| `agx-orin` | tier-2-deep-strategist | — | present (unreachable) |

The `agx-orin` node shows drift: its defined state is `active` but detected state is `unreachable`. Its loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port `8080`.

## 3. Deployment & Wiring

### systemd Service Unit (Tier-1 Example)

The `llama-server` on `maynard-Z170N-Gaming-5` is managed via a systemd service deployed through the `tune-z170n-coder.yml` Ansible playbook. The unit configuration:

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

- **`--n-gpu-layers 99`**: Offloads all layers to GPU (effectively unlimited).
- **`--ctx-size`**: Context window size (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: Quantized KV cache at 8-bit to reduce VRAM usage.
- **`-fa on`**: Enables Flash Attention for faster inference.
- **`--parallel 1`**: Single concurrent request to avoid VRAM contention.
- **`--jinja`**: Uses Jinja2 chat template for proper

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:55 PM EST.*
