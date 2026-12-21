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

- **`@`-mention overrides** — explicit user intent always wins.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to `CODE`.
- **Short-prompt fallback** — ≤4 words with no known target → `CHAT`.
- **Default** — if the 3B model call times out or fails, the prompt defaults to `CODE` (unless strategy triggers are present, then `STRATEGY`).

## 2. Configuration & Components

### Model Paths & Environment Variables

Configuration is centralized in `config.py`, which reads from a `.env` file and provides sensible defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model endpoint |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). On `agx-orin`, Qdrant vector DB runs on port `6333` and the RAG service (`raphael-rag`) on port `8002`.

### llama-server systemd Unit

The Ansible playbook (`tune-z170n-coder.yml`) deploys a systemd service with these key flags:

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

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (effectively unlimited for the model sizes used).
- **`--ctx-size`** — context window; the homelab standard is `24,576` tokens.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — 8-bit quantized KV cache to reduce VRAM pressure.
- **`-fa on`** — enables Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request (appropriate for single-GPU setups).
- **`--jinja`** — uses Jinja2 chat templates for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — systemd auto-restarts on crash after 5 seconds.

### Infrastructure Profile (`profile_infra.yaml`)

The infrastructure profile tracks defined vs. detected state for each node, including loaded models, service ports, and drift status. All three inference nodes currently report **zero drift**—defined intent matches detected reality.

## 3. Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper service |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` | RAG service |

### Ansible Playbooks

Deployment is managed through `homelab-iac` playbooks:

- **`z170n.yml`** — provisions the Tier-1 `llama-server` on `maynard-Z

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:01 AM EST.*
