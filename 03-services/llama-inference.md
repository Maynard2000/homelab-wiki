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
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt CHAT** — prompts ≤4 words with no known target host or file extension default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are managed via `config.py` and a `.env` file:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coder model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). On `agx-orin`, Qdrant vector DB runs on port `6333` and the RAG service on port `8002`.

### llama-server Flags (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` reveals the canonical `llama-server` invocation:

```
llama-server \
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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` restricts to a single concurrent request (appropriate for a single-GPU node).

### Profile Infrastructure (`profile_infra.yaml`)

The `profile_infra.yaml` file provides a declarative snapshot of each node's roles, services, and loaded models. It tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

For example, `agx-orin` is defined as `tier-2-deep-strategist` with `llama-server` on port `8080`, but its detected status is `unreachable`—flagging drift. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS`.

## 3. Deployment & Wiring

### Ports & Endpoints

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

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:03 AM EST.*
