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
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 3 | ≤4 words, no known targets | `CHAT` |
| 4 | Tool keywords (status, deploy, git…) | `CODE` |
| 5 | 3B model fallback call | Model decides |
| 6 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service endpoints on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). On `agx-orin`, the RAG service runs on `:8002` and a vision model is available on-demand at `:8082`.

### Hardware Profiles

- **Tier-0 (`orin-nano`):** NVIDIA Jetson-class SoC, aarch64 architecture. Runs the lightweight 3B model for triage, STT, TTS, and edge tasks.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs Qwen2.5-Coder-7B for rapid coding tasks, tool-calling loops, and log compression.
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin (32 GB unified RAM, aarch64). Runs Qwen4-35B-A3B-UD-IQ4_XS for complex architecture decisions, root-cause diagnostics, and multi-file code surgery.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference endpoints without code changes.

## 3. Deployment & Wiring

### systemd Service Unit (Tier-1 Example)

The `llama-server` on `maynard-Z170N-Gaming-5` is managed via a systemd unit deployed by the `tune-z170n-coder.yml` Ansible playbook:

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

- `--n-gpu-layers 99`: Offload all layers to GPU (capped at available VRAM).
- `--ctx-size`: Context window size (24,576 tokens per homelab-iac README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantized KV cache to reduce VRAM usage.
- `-fa on`: Enable Flash Attention for faster inference.
- `--parallel 1`: Single concurrent request (avoids VRAM contention).
- `--jinja` + `--chat-template-file`: Use Jinja2 chat template for proper message formatting.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Deploy/update llama-server unit |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | General Z170N provisioning |

Both playbooks use a `Restart llama-server` handler that performs `daemon_reload` and service restart on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:08 PM EST.*
