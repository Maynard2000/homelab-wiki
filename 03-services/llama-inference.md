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

- **`@`-mention overrides** — explicit user intent always wins. `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log`, `wiki` route to CODE.
- **Short-prompt heuristic** — ≤4 words with no known target names → CHAT.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; default is CODE.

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

Additional service URLs (vision, STT, TTS, RAG) are also defined in `config.py` and point primarily to `orin-nano` and `agx-orin`.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile declares each node's roles, services, and loaded models:

| Node | Accelerator | Key Services |
|------|-------------|--------------|
| `orin-nano` | Jetson (aarch64) | Router `:8085`, STT `:8001`, TTS `:8880` |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti (11 GB) | llama-server `:8080` |
| `agx-orin` | Jetson AGX Orin (32 GB) | llama-server `:8080`, RAG `:8002`, Qdrant `:6333` |

The `agx-orin` node also has a **future** role for vision inference (`Qwen2.5-VL-7B` on `:8082`, systemd socket-activated on demand).

## 3. Deployment & Wiring

### systemd Service Template (Z170N)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` unit. Key flags from the systemd template:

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

Notable settings:

- **`--n-gpu-layers 99`** — offload all layers to GPU (1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — set to `24,576` tokens per the homelab-iac README.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit larger context in VRAM.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **`--parallel 1`** — single-slot inference (no concurrent requests on this node).
- **`--jinja` + `--chat-template-file`** — Jinja-based chat template for correct token formatting.

The playbook uses a `notify` handler to `daemon_reload` and restart the service on config changes.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM | `agx-orin` | `8080` |
| Vision (future) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:27 AM EST.*
