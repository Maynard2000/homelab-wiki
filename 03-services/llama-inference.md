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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **Length threshold** — prompts ≥601 characters auto-escalate to STRATEGY.
- **LLM fallback** — if all heuristics are ambiguous, the 3B model classifies with a strict one-word system prompt.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Additional nodes can be registered at runtime via `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects), parsed by `get_extra_llm_nodes()`.

### Model Identifiers

Each tier references a specific model identifier reported by its `llama-server`:

- **Tier-0 (`orin-nano`):** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` — quantized 3B model for fast triage.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** `qwen2.5-coder-7b` — detected as running on port `8080`.
- **Tier-2 (`agx-orin`):** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — a 35B MoE model split across two shards, quantized to IQ4_XS.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node. Key observations:

- **`agx-orin`** has drift: defined as `active` but detected as `unreachable`. Its loaded model is confirmed as the 35B Qwen4 shard on `:8080`.
- **`maynard-Z170N-Gaming-5`** has no drift—defined and detected states match. Running `qwen2.5-coder-7b` on `:8080`.
- **`orin-nano`** is registered and hosts the router, STT, TTS, and mapper services.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `tune-z170n-coder.yml` Ansible playbook manages the `llama-server` systemd unit on the 1080 Ti node. Key flags:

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
```

| Flag | Purpose |
|------|---------|
| `--n-gpu-layers 99` | Offload all layers to GPU |
| `--ctx-size` | Context window (24,576 tokens) |
| `--parallel 1` | Single concurrent request |
| `--jinja` | Use Jinja chat template |
| `--cache-type-k/v q8_0` | Quantized KV cache to save VRAM |
| `-fa on` | Enable Flash Attention |

The service uses `Restart=always` with `RestartSec=5` and is triggered via `WantedBy=multi-user.target`. The playbook includes a handler that performs `daemon_reload` and restart on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:33 AM EST.*
