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
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` → CODE.
- **Short-prompt fallback** — ≤4 words with no known target → CHAT.
- **LLM fallback** — ambiguous prompts hit the 3B model at `ROUTER_URL` with a strict system prompt demanding a single-word answer.
- **Default** — if all else fails, STRATEGY triggers win; otherwise CODE.

### Supporting Services

The `config.py` file reveals additional endpoints beyond the three inference tiers:

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Vision | `agx-orin` | `8082` | Qwen2.5-VL-7B (on-demand) |
| STT | `orin-nano` | `8001` | Speech-to-text |
| TTS | `orin-nano` | `8880` | Text-to-speech |
| RAG | `agx-orin` | `8002` | Raphael RAG service |
| Mapper | `orin-nano` | `8003` | Infrastructure mapper |

An `EXTRA_LLM_NODES` environment variable allows dynamic addition of further inference nodes via JSON configuration.

## 2. Configuration & Components

### Model Paths & Aliases

Each tier's model is configured via environment variables with sensible defaults in `config.py`:

| Tier | Env Var | Default Model Path |
|------|---------|--------------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model is a multi-part GGUF (split across two files), indicating a large quantized model that exceeds single-file limits.

### llama-server systemd Unit (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` templates a systemd service for the Z170N node. Key flags:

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

Notable settings:

- **`--n-gpu-layers 99`** — offloads all layers to GPU (GTX 1080 Ti with 11 GB VRAM).
- **`--ctx-size`** — set to `24,576` tokens per the homelab-iac README.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — 8-bit quantized KV cache to reduce VRAM pressure.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`--parallel 1`** — single concurrent request (VRAM-constrained hardware).
- **`--jinja`** — uses Jinja2 chat template for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — auto-restarts on crash with 5-second delay.

### Infrastructure Profile

The `profile_infra.yaml` confirms each node's role and loaded models:

| Node | Role | Loaded Model |
|------|------|--------------|
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B-UD-IQ4_XS |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | qwen2.5-coder-7b |
| `orin-nano` | edge/gateway | Qwen2.5-3B-Instruct |

The `agx-orin` node also runs `qdrant` (port `6333`) and `raphael-rag` (port `8002`) as co-located services.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Hostname | Port |
|---------|----------|------|
| Tier-0 (3B) | `orin-nano` | `8085` |
| Tier-1 (7B) | `maynard-Z

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:33 PM EST.*
