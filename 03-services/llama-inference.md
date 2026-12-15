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
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (hardware, status, deploy…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |

If the model call times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

## 2. Configuration & Components

### Model Paths & Aliases

Each backend serves a specific GGUF model identified in `config.py`:

| Host | Model Identifier | Alias |
|------|-----------------|-------|
| `orin-nano` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | `qwen2.5-3b-instruct` |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `qwen2.5-coder-14b` |
| `agx-orin` | `UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | — |

The `Z170N_MODEL` config defaults to `qwen2.5-coder-7b`, while the systemd unit on the 1080 Ti uses `--alias qwen2.5-coder-14b`—reflecting a model upgrade path where the alias remains stable even as the underlying GGUF changes.

### llama-server Flags (Tier-1 Reference)

The Ansible playbook `tune-z170n-coder.yml` defines the canonical systemd unit for the 1080 Ti node:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}  # context window (24,576 per README)
--parallel 1             # single concurrent request
--jinja                  # enable Jinja chat template
--chat-template-file     # explicit template path
--cache-type-k q8_0      # KV cache quantization (K)
--cache-type-v q8_0      # KV cache quantization (V)
-fa on                   # Flash Attention enabled
```

These flags balance throughput and VRAM usage on the GTX 1080 Ti's 11 GB frame buffer. The `q8_0` KV cache halves memory versus `f16` while maintaining quality.

### Service Endpoints

| Service | URL Pattern |
|---------|-------------|
| Router (triage) | `http://orin-nano.home:8085/v1` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Tier-1 LLM | `http://z170n.home:8080` |
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |

The `config.py` also supports `EXTRA_LLM_NODES`—a JSON-encoded environment variable allowing additional inference endpoints to be registered dynamically without code changes.

## 3. Deployment & Wiring

### Systemd Unit Template

Each `llama-server` instance runs as a systemd service (`llama-server.service`) with:

- **Type:** `simple`
- **User:** templated via `{{ service_user }}`
- **Restart:** `always` with 5-second delay
- **WantedBy:** `multi-user.target`
- **Dependency:** `After=network.target`

The Ansible handler `Restart llama-server` triggers `daemon_reload: true` followed by `state: restarted` whenever the unit file or model path changes.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy Tier-1 coder server |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Tune flags, KV cache, context |

Both playbooks use Jinja2 variables (`{{ llama_bin }}`, `{{ model_path }}`, `{{ bind_host }}`, `{{ bind_port }}`, `{{ ctx_size }}`, `{{ template_path }}`) sourced from inventory and group vars.

### Port Map

| Port | Host | Service |
|------|------|---------|
| `8080` | `orin-nano` | Tier-0 triage LLM |
| `8080` | `maynard-Z170N-Gaming-5` | Tier-1 coder LLM |
| `8080` | `agx-orin` | Tier-2 strategist LLM |
| `8082` | `agx-orin` | Vision model (on-demand) |
| `8085` | `orin-nano` | T

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:59 AM EST.*
