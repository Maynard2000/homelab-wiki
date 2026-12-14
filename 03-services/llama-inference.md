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

**Classification heuristics (in priority order):**

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git, gpu…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default on timeout/error | `CODE` |

---

## 2. Configuration & Components

### Model Paths & Aliases

Each backend loads a specific GGUF model. The `config.py` file centralizes all paths and URLs:

| Host | Model File / Alias | Port |
|------|--------------------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | `8085` (router) |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | `8080` |

The `agx-orin` model is split across two shards (`-00001-of-00002.gguf`), loaded via `llama-server`'s native multi-part GGUF support.

### Key `llama-server` Flags (Z170N Playbook)

The Ansible playbook `tune-z170n-coder.yml` (and `z170n.yml`) deploys the Tier-1 server with these critical flags:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }} # context window (24,576 tokens)
--parallel 1              # single concurrent request
--jinja                   # enable Jinja chat template
--chat-template-file      # custom template path
--cache-type-k q8_0       # 8-bit KV cache (keys)
--cache-type-v q8_0       # 8-bit KV cache (values)
-fa on                    # Flash Attention enabled
--alias qwen2.5-coder-14b # model alias for API
```

The `q8_0` KV cache quantization is essential on the GTX 1080 Ti's 11 GB VRAM—it halves memory usage versus `f16` while maintaining quality.

### Environment Variables

All URLs are configurable via `.env` or environment variables:

| Variable | Default |
|----------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |
| `RAG_URL` | `http://agx-orin.home:8002` |

Additional LLM nodes can be registered via the `EXTRA_LLM_NODES` JSON environment variable, parsed by `get_extra_llm_nodes()` in `config.py`.

---

## 3. Deployment & Wiring

### Systemd Service (Z170N)

The `llama-server` runs as a systemd service managed by Ansible. Key unit file properties:

```ini
[Unit]
After=network.target

[Service]
Type=simple
User={{ service_user }}
ExecStart={{ llama_bin }} -m {{ model_path }} \
  --host {{ bind_host }} --port {{ bind_port }} \
  --n-gpu-layers 99 --ctx-size {{ ctx_size }} \
  --parallel 1 --jinja --fa on \
  --cache-type-k q8_0 --cache-type-v q8_0
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

The service auto-restarts on failure with a 5-second delay. The Ansible handler `Restart llama-server` triggers `daemon_reload` and `state: restarted` after any template change.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy Tier-1 coder server |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Tune/optimize Tier-1 config |

Both playbooks use Jinja2 templating for model paths, ports, and context sizes, making them reusable across hardware changes.

###

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:47 AM EST.*
