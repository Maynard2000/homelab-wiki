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
| 4 | Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git, etc.) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

---

## 2. Configuration & Components

### Service Configuration (`config.py`)

All endpoint URLs and model paths are centralized in `config.py` with environment-variable overrides via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts, allowing dynamic registration of additional inference nodes without code changes.

### Model Paths

| Host | Model Identifier |
|------|-----------------|
| `orin-nano` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` |
| `agx-orin` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node. Current drift status:

| Node | Defined | Detected | Drift |
|------|---------|----------|-------|
| `agx-orin` | active | unreachable | present |
| `maynard-Z170N-Gaming-5` | active | active | none |
| `orin-nano` | active | — | — |

`agx-orin` currently shows drift (defined as active but detected unreachable), indicating it may be offline or network-disconnected.

---

## 3. Deployment & Wiring

### systemd Service (Tier-1: Z170N)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service with these key flags:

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

Key flags explained:

- `--n-gpu-layers 99`: Offload all layers to GPU (1080 Ti has 11 GB VRAM).
- `--ctx-size`: Context window (24,576 tokens per homelab-iac README).
- `--cache-type-k/v q8_0`: Quantized KV cache to fit larger contexts in VRAM.
- `-fa on`: Flash Attention enabled for faster inference.
- `--parallel 1`: Single concurrent request (VRAM-constrained).
- `--jinja`: Use Jinja2 chat template for proper formatting.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B) | `orin-nano` | `8085` |
| Tier-1 Coder (7B) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 Strategist (35B) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| STT | `orin-nano` | `

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:59 PM EST.*
