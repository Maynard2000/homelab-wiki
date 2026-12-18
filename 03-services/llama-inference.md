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

- **`@`-mentions** provide hard overrides: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (e.g., `status`, `health`, `restart`, `deploy`, `git`, `gpu`) route to CODE.
- **Short prompts** (≤4 words) with no known target keywords default to CHAT.
- **Fallback**: if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to CODE.

### Supporting Services

Beyond the three inference tiers, `config.py` reveals additional endpoints:

| Service | Host | Port |
|---------|------|------|
| Vision (Qwen2.5-VL-7B) | `agx-orin` | `8082` |
| STT (Speech-to-Text) | `orin-nano` | `8001` |
| TTS (Text-to-Speech) | `orin-nano` | `8880` |
| RAG (Retrieval-Augmented Gen) | `agx-orin` | `8002` |
| Qdrant (Vector DB) | `agx-orin` | `6333` |
| Mapper | `orin-nano` | `8003` |

The `EXTRA_LLM_NODES` environment variable allows dynamic registration of additional inference nodes via a JSON array of `{id, url}` objects, parsed by `get_extra_llm_nodes()`.

---

## 2. Configuration & Components

### Model Paths & Aliases

From `config.py`, each tier's model is identified by environment variable with sensible defaults:

| Tier | Env Var | Default Model Path |
|------|---------|--------------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model is a **split GGUF** (two shards), indicating a large model quantized to fit within the AGX Orin's 32 GB unified memory.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile declares each node's roles, services, and drift status:

- **`agx-orin`**: Roles `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `raphael-rag` (`:8002`), `qdrant` (`:6333`). Future: vision inference, ML offload. Current drift: `present` (defined `active`, detected `unreachable`).
- **`maynard-Z170N-Gaming-5`**: Roles `tier-1-fast-tactician`, `bare-metal-inference`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`, model `qwen2.5-coder-7b`). Drift: `none`.
- **`orin-nano`**: Registered, hosts the router and auxiliary services (STT, TTS, mapper).

### llama-server Flags (from Ansible Playbooks)

The `tune-z170n-coder.yml` playbook reveals the systemd unit template for the Z170N node:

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

Key flags:

- **`--n-gpu-layers 99`**: Offload all layers to GPU (the 1080 Ti has 11 GB VRAM).
- **`--ctx-size`**: Context window (24,576 tokens per the README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: 8-bit quantized KV cache to save VRAM.
- **`-fa on`**: Flash Attention enabled for faster inference.
- **`--parallel 1`**: Single concurrent request (avoids VRAM contention).
- **`--jinja`**: Use Jinja2 chat template for proper message formatting.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Hostname | Port |
|---------|----------|------|
| Tier-0 (

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:13 AM EST.*
