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

- **`@`-mention overrides** — explicit mentions short-circuit all other logic.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force `STRATEGY`.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to `CODE`.
- **Short-prompt guard** — prompts ≤4 words with no known target names default to `CHAT`.
- **Fallback** — if all heuristics are inconclusive, the 3B model is queried with a strict system prompt demanding a single-word answer.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep strategist |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast tactician |
| `VISION_URL` | `http://agx-orin.home:8082/v1/...` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/...` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/...` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model identifiers are also configurable:

- **Tier-0:** `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `Z170N_MODEL` → `qwen2.5-coder-7b`
- **Tier-2:** `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects for additional backends beyond the core three.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

| Node | Hardware | Key Services |
|------|----------|-------------|
| `agx-orin` | Jetson AGX Orin, aarch64 | `llama-server` (`:8080`), `qdrant` (`:6333`), `raphael-rag` (`:8002`) |
| `maynard-Z170N-Gaming-5` | i7-6700K, GTX 1080 Ti | `llama-server` (`:8080`) |
| `orin-nano` | Jetson (edge) | Router (`:8085`), STT (`:8001`), TTS (`:8880`) |

The profile distinguishes between `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). Drift is flagged when detected state diverges from defined state—for example, `agx-orin` currently shows `drift: present` with status `unreachable`.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The `llama-server` on the Z170N is managed via an Ansible playbook (`tune-z170n-coder.yml`) that templates a systemd unit:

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
- `--parallel 1` — single concurrent request to avoid VRAM pressure.
- `--jinja` — use Jinja2 chat template for proper token formatting.

The playbook includes a handler that triggers `daemon_reload` and service restart on config changes.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:35 AM EST.*
