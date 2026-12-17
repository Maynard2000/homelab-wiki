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
| 8 | Default fallback | `CODE` |

### Supporting Services on `agx-orin`

Beyond the Tier-2 LLM, `agx-orin` hosts:

- **Qdrant** (`:6333`) — vector database for RAG retrieval.
- **Raphael-RAG** (`:8002`) — retrieval-augmented generation service.
- **Vision model** (`:8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

---

## 2. Configuration & Components

### `config.py` — Central Endpoint Registry

All service URLs and model paths are defined in `config.py` with environment-variable overrides via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision inference |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Infrastructure mapper |

Model identifiers are also configurable:

- `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- `Z170N_MODEL` → `qwen2.5-coder-7b`
- `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### `profile_infra.yaml` — Declared State

The infrastructure profile declares each node's roles, services, and expected state. Drift detection compares `defined` (operator intent) against `detected` (machine reality). For example, `agx-orin` currently shows drift: its status is `defined: active` but `detected: unreachable`.

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example: Z170N)

The `tune-z170n-coder.yml` Ansible playbook manages the `llama-server` systemd unit on the GTX 1080 Ti host:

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
```

Key flags:

- `--n-gpu-layers 99` — offload all layers to GPU.
- `--ctx-size` — context window (24,576 tokens per homelab-iac README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0` — quantized KV cache to fit within VRAM.
- `-fa on` — Flash Attention enabled.
- `--parallel 1` — single concurrent request (VRAM-constrained).
- `--jinja` + `--chat-template-file` — Jinja2 chat template for correct token formatting.

The playbook uses a `notify: Restart llama-server` handler with `daemon_reload: true` to apply config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-n

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:46 AM EST.*
