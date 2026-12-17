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

### Classification Heuristics

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mention | `@router`, `@3b` | `CHAT` |
| `@`-mention | `@14b`, `@tactician` | `CODE` |
| `@`-mention | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Keyword | architect, refactor, playbook, systemd | `STRATEGY` |
| Keyword | hardware, status, deploy, git, gpu | `CODE` |
| Short prompt (≤4 words, no known targets) | — | `CHAT` |
| Length ≥ 601 characters | — | `STRATEGY` |
| Fallback (3B model call) | — | Model decides |

If the 3B model call times out or fails, the router falls back to keyword matching; if no strategy keywords are found, it defaults to `CODE`.

---

## 2. Configuration & Components

### Model Paths & Aliases

Each backend loads a specific GGUF model file. The `config.py` module centralizes all host, port, and model references:

| Host | Model File / Alias | Port |
|---|---|---|
| `orin-nano` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | `8085` (router) |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | `8080` |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | `8080` |

The `agx-orin` model is split across two shards (`00001-of-00002.gguf`), stored under `/opt/models/UD-IQ4_XS/`.

### Environment Variables

All URLs and model identifiers are overridable via `.env` or environment variables:

- `ROUTER_URL` — defaults to `http://orin-nano.home:8085/v1`
- `ORIN_LLM_URL` — defaults to `http://agx-orin.home:8080/v1`
- `Z170N_LLM_URL` — defaults to `http://z170n.home`
- `VISION_URL` — `http://agx-orin.home:8082/v1/chat/completions` (on-demand vision model)
- `EXTRA_LLM_NODES` — JSON array of additional `{id, url}` nodes for dynamic scaling

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks each node's defined roles, services, and drift status. Key observations:

- **`agx-orin`**: Defined as `tier-2-deep-strategist` and `edge-ai-worker`. Runs `llama-server` on `:8080`, `qdrant` on `:6333`, and `raphael-rag` on `:8002`. Currently detected as **unreachable** (drift: present).
- **`maynard-Z170N-Gaming-5`**: Defined and detected as `tier-1-fast-tactician`. Running `qwen2.5-coder-7b` on `:8080`. Drift: **none**.
- **`orin-nano`**: Registered and hosts the router triage service.

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example: Z170N)

The Ansible playbook `tune-z170n-coder.yml` manages the `llama-server` systemd unit on the GTX 1080 Ti node. Key flags:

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
|---|---|
| `--n-gpu-layers 99` | Offload all layers to GPU |
| `--ctx-size` | Context window (24,576 tokens) |
| `--cache-type-k/v q8_0` | 8-bit quantized KV cache |
| `-fa on` | Enable Flash Attention |
| `--parallel 1` | Single concurrent request |
| `--jinja` | Use Jinja chat template |

The service is configured with `Restart=always` and `RestartSec=5`. The Ansible handler triggers `daemon_reload` and restart on template changes.

### Port Map

| Service | Host | Port |
|---|---|---|
| Triage Router | `orin-nano` | `8085` |
| LLM (Tier-1) | `maynard-Z170N` | `8080` |
| LLM (Tier-2) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `808

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:02 AM EST.*
