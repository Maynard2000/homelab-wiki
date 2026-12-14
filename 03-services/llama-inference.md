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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **LLM fallback** — if no heuristic fires, the 3B model is queried with a strict one-word system prompt. On timeout or error, the default is CODE (with a secondary strategy-keyword check).

## 2. Configuration & Components

### Model Paths & Aliases

| Host | Model File / Alias | Context | KV Cache |
|------|--------------------|---------|----------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | default | default |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 24,576 | `q8_0` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 24,576 | `q8_0` |

The Z170N also has a **future/alternate** configuration for `Qwen2.5-Coder-14B-Instruct` (per `homelab-iac/README.md`), which would use the same 24,576 context and `q8_0` KV cache but with `--parallel 1` and Flash Attention enabled.

### `config.py` — Central Endpoint Registry

All service URLs are defined in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG service |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Infra mapper |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional backends beyond the core three.

### `profile_infra.yaml` — Declared State

The infrastructure profile tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) roles and services. Drift is calculated by comparing defined vs. detected. For example, `agx-orin` is currently showing drift: its status is `defined: active` but `detected: unreachable`.

## 3. Deployment & Wiring

### systemd Service (Z170N — `tune-z170n-coder.yml`)

The Ansible playbook `lab-runner/playbooks/tune-z170n-coder.yml` manages the llama-server systemd unit on the Z170N. Key flags:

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

- **`--n-gpu-layers 99`** — offload all layers to GPU (1080 Ti has 11 GB VRAM).
- **`--jinja`** — use Jinja2 chat template for proper tool-calling format.
- **`--cache-type-k/v q8_0`** — quantized KV cache to fit larger context in VRAM.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`Restart=always` / `RestartSec=5`** — auto-recovery on crash.

The playbook uses a handler (`Restart llama-server`) that triggers `daemon_reload` and `

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:39 PM EST.*
