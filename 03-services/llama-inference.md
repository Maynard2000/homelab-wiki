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
| 1 | `@`-mention match | Direct tier |
| 2 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 3 | ≤4 words, no known targets | `CHAT` |
| 4 | Tool keywords (status, deploy, git…) | `CODE` |
| 5 | 3B model fallback call | Model decides |
| 6 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment

All model identifiers and endpoints are centralized in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper (`:8003`). On `agx-orin`: RAG (`:8002`), Qdrant vector DB (`:6333`), and an on-demand vision model (`:8082`).

### Tier-1 systemd Unit (Z170N)

The `llama-server` service on the 1080 Ti host is managed via Ansible playbook `tune-z170n-coder.yml`:

```ini
[Service]
Type=simple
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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to fit within 11 GB VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent sequences.

### Tier-2 (AGX Orin)

The AGX Orin runs `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model with 3B active parameters) on 32 GB unified RAM. It serves on port `8080` with a 24,576-token context window and `q8_0` KV cache. The profile confirms the model is loaded and active.

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `8002` | Raphael RAG |
| `agx-orin` | `6333` | Qdrant vector DB |

### Ansible Playbooks

- **`z170n.yml`** — Deploys and configures the Tier-1 `llama-server` systemd unit on the Z170N host.
- **`tune-z170n-coder.yml`** — Manages the coder-specific unit with full flag configuration and a `Restart llama-server` handler that triggers `daemon_reload` + `state: restarted`.

### Service Management

All `llama-server` instances run as systemd services (`llama-server.service`) with `Restart=always` and `RestartSec=5`. The `profile_infra.yaml` tracks defined vs. detected state per node, flagging drift (e.g., `agx-orin` currently shows `drift: present` with status `unreachable`).

### Caller Integration

Clients reference backends via `config.py` URLs. The `EXTRA_LLM_NODES`

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:39 AM EST.*
