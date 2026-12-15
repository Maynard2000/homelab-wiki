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
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt CHAT gate** — prompts ≤4 words with no known target host or file extension default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `wiki`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Model Paths & Aliases

| Host | Model File / Alias | Port |
|------|---------------------|------|
| `orin-nano` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | `8085` |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | `8080` |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | `8080` |

The `config.py` module centralises all endpoint URLs via environment variables with sensible defaults:

- `ROUTER_URL` → `http://orin-nano.home:8085/v1`
- `Z170N_LLM_URL` → `http://z170n.home`
- `ORIN_LLM_URL` → `http://agx-orin.home:8080/v1`
- `VISION_URL` → `http://agx-orin.home:8082/v1/chat/completions` (on-demand Qwen2.5-VL-7B)

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts, allowing dynamic addition of inference backends without code changes.

### Hardware Profiles

- **Tier-0 (`orin-nano`)** — NVIDIA Jetson Orin Nano, ARM aarch64. Runs the 3B model for triage, plus STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`).
- **Tier-1 (`maynard-Z170N-Gaming-5`)** — Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM). Runs Qwen2.5-Coder-7B with `--n-gpu-layers 99` (full offload), `--ctx-size 24576`, `q8_0` KV cache, Flash Attention enabled, `--parallel 1`.
- **Tier-2 (`agx-orin`)** — NVIDIA Jetson AGX Orin (32 GB unified RAM). Runs the 35B MoE model with `q8_0` KV cache, Flash Attention, `--parallel 1`. Also hosts Qdrant (`:6333`) and Raphael-RAG (`:8002`).

## 3. Deployment & Wiring

### systemd Service Template

All llama-server instances are managed via Ansible-deployed systemd units. The canonical template (from `tune-z170n-coder.yml`):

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
  --alias {{ model_alias }}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key flags: `--jinja` enables Jinja2 chat-template rendering, `--cache-type-k/v q8_0` quantises KV cache to save VRAM, `-fa on` enables Flash Attention for faster inference.

### Ansible Playbooks

- **`z170n.yml`** — deploys the Tier-1 llama-server on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`** — tunes and restarts the coder service; includes a handler (`Restart llama-server`) that runs `daemon_reload: true` and `state: restarted`.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Triage Router | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082`

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:29 PM EST.*
