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

| Rule | Result |
|------|--------|
| `@router`, `@3b` mention | `CHAT` |
| `@14b`, `@tactician` mention | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| ≤4 words with no known target | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model single-word classification | Model decides |
| Default on timeout/error | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All endpoints are configured via `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 GGUF path |

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). The `agx-orin` node also runs Qdrant (`:6333`) and the RAG service (`:8002`).

### llama-server systemd Unit (Tier-1 Example)

The Z170N playbook (`tune-z170n-coder.yml`) deploys a systemd service with these key flags:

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

- **`--n-gpu-layers 99`** — offload all layers to GPU (effectively unlimited).
- **`--ctx-size`** — context window (24,576 tokens per homelab-iac README).
- **`--cache-type-k/v q8_0`** — 8-bit quantized KV cache to save VRAM.
- **`-fa on`** — enable Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request (avoids VRAM contention).
- **`--jinja`** — use Jinja2 chat template for proper formatting.

## 3. Deployment & Wiring

### Ports & Service Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `8002` | RAG service |
| `agx-orin` | `6333` | Qdrant vector DB |

### Ansible Playbooks

- **`z170n.yml`** — deploys and configures the Tier-1 `llama-server` on the Z170N node.
- **`tune-z170n-coder.yml`** — manages the systemd unit, model path, and restart handlers. Uses `notify: Restart llama-server` with `daemon_reload: true` to apply config changes.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for drift monitoring:

- **`maynard-Z170N-Gaming-5`** — registered, active, no drift

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:28 PM EST.*
