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

**Classification heuristics in priority order:**

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Length ≥ 601 chars | `STRATEGY` |
| 3 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 4 | ≤ 4 words, no known targets | `CHAT` |
| 5 | Tool keywords (status, deploy, git…) | `CODE` |
| 6 | 3B model fallback call | Model decides |
| 7 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for dynamic node discovery.

### llama-server Flags (Tier-1 reference)

The Z170N playbook (`tune-z170n-coder.yml`) reveals the canonical flag set:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}
--parallel 1             # single concurrent request
--jinja                  # Jinja2 chat template
--chat-template-file     # explicit template path
--cache-type-k q8_0      # 8-bit KV cache (keys)
--cache-type-v q8_0      # 8-bit KV cache (values)
-fa on                   # Flash Attention enabled
--alias qwen2.5-coder-14b
```

The `q8_0` KV cache quantization halves memory vs. `f16` while maintaining quality—critical on the 1080 Ti's 11 GB VRAM.

### Service Architecture per Node

From `profile_infra.yaml`, each node's defined services:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (3B) | `8080` | `llama-server.service` |
| `orin-nano` | Router | `8085` | (triage app) |
| `orin-nano` | STT | `8001` | audio transcription |
| `orin-nano` | TTS | `8880` | audio synthesis |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | raphael-rag | `8002` | `raphael-rag.service` |
| `agx-orin` | qdrant | `6333` | `qdrant.service` |
| `agx-orin` | Vision (on-demand) | `8082` | socket-activated |

## 3. Deployment & Wiring

### systemd Unit Pattern

Each `llama-server` instance runs as a systemd service with `Restart=always` and `RestartSec=5`. The unit template (from `tune-z170n-coder.yml`):

```ini
[Unit]
Description=llama-server inference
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

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy/configure Tier-1 llama-server |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Tune coder model flags & restart |

Both playbooks use a `notify: Restart llama-server` handler that performs `daemon_reload: true` followed by `state: restarted`.

### Port Map Summary

| Port | Service | Host |
|------|---------|------|
| `8080` | llama-server (primary LLM) | all three tiers |
| `8

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:26 PM EST.*
