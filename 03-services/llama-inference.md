# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate `llama-server` endpoint.

**Classification heuristics (priority order):**

| Rule | Result |
|------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| ≤4 words, no known targets | `CHAT` |
| Fallback: 3B model single-word classification | Model decides |

## 2. Configuration & Components

### `config.py` — Central Endpoint Registry

All service URLs are defined in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/…` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/…` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/…` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable: `Z170N_MODEL` defaults to `qwen2.5-coder-7b`, `ORIN_MODEL` points to the `Qwen4-35B-A3B-UD-IQ4_XS` GGUF on `agx-orin`, and `ORIN_NANO_MODEL` references `Qwen2.5-3B-Instruct-Q4_K_M.gguf`.

### `profile_infra.yaml` — Declared State

The infrastructure profile tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) states. Key observations:

- **`agx-orin`**: Defined as `tier-2-deep-strategist` with `llama-server` on port `8080` and `raphael-rag` on `8002`. Currently detected as **unreachable** (drift: present). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`**: Defined and detected as `tier-1-fast-tactician`. Running `qwen2.5-coder-7b` on port `8080`. Drift: none.
- **`orin-nano`**: Registered, hosts the router and edge services.

### Extra LLM Nodes

`config.py` supports dynamic node injection via the `EXTRA_LLM_NODES` environment variable—a JSON array of objects with `id` and `url` keys, parsed by `get_extra_llm_nodes()`.

## 3. Deployment & Wiring

### systemd Service (Tier-1: `z170n`)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit for the 1080 Ti inference server:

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

| Flag | Value | Effect |
|------|-------|--------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24,576` | Context window size |
| `--cache-type-k/v` | `q8_0` | 8-bit quantized KV cache |
| `-fa` | `on` | Flash Attention enabled |
| `--parallel` | `1` | Single concurrent request |
| `--jinja` | — | Jinja2 chat template engine |

The playbook includes a handler that performs `daemon_reload` and restarts the service on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `z170n` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `80

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:44 AM EST.*
