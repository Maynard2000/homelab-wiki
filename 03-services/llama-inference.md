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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **Length threshold** — prompts ≥601 characters automatically escalate to STRATEGY.
- **LLM fallback** — if all heuristics are ambiguous, the 3B model is queried with a strict single-word system prompt (`TRIAGE_SYSTEM`) and a 2.5-second timeout. If the LLM call fails, the function falls back to a final keyword check and defaults to CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables (`config.py`)

All endpoints and model identifiers are driven by environment variables with sensible defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model endpoint |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). On `agx-orin`, the RAG service runs on port `8002` and Qdrant vector DB on port `6333`.

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file defines each node's roles, services, and drift status:

- **`agx-orin`** — roles: `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `raphael-rag` (`:8002`), `qdrant` (`:6333`). Currently loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`. Drift status: **present** (defined as active, detected as unreachable).
- **`maynard-Z170N-Gaming-5`** — roles: `tier-1-fast-tactician`, `bare-metal-inference`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`). Drift status: **none**.
- **`orin-nano`** — registered and active, hosts the router and edge services.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic addition of inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service (Tier-1 / Z170N)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd unit for `llama-server` on the Z170N box. Key flags:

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

Notable settings: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k q8_0` and `--cache-type-v q8_0` use 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits to a single concurrent request. The service restarts automatically after 5 seconds on failure

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:15 AM EST.*
