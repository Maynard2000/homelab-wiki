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
- **Tool triggers** — keywords like `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`, `rag`, `wiki`, `log` route to CODE.
- **Short-prompt fallback** — prompts of ≤4 words with no known target names default to CHAT.
- **LLM fallback** — if heuristics are inconclusive, the 3B model is called with a strict system prompt requiring a single-word answer (`CHAT`, `CODE`, or `STRATEGY`). If the call times out or fails, the default is CODE.

### Supporting Services

Beyond the three inference tiers, `config.py` defines additional service endpoints that integrate with the pipeline:

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Vision | `agx-orin` | `8082` | Qwen2.5-VL-7B (on-demand) |
| STT | `orin-nano` | `8001` | Speech-to-text |
| TTS | `orin-nano` | `8880` | Text-to-speech |
| RAG | `agx-orin` | `8002` | Retrieval-augmented generation |
| Mapper | `orin-nano` | `8003` | Infrastructure mapper |

The `EXTRA_LLM_NODES` environment variable allows dynamic registration of additional inference endpoints via a JSON array of `{id, url}` objects, parsed by `get_extra_llm_nodes()`.

---

## 2. Configuration & Components

### Model Paths & Aliases

Each tier's model is configured via environment variables with sensible defaults in `config.py`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model on `agx-orin` uses a **split GGUF** (two shards), loaded by `llama-server` transparently. The `profile_infra.yaml` confirms the loaded model as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port `8080`.

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM SoC | Integrated (nvgpu) |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00GHz | NVIDIA GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin | Orin (nvgpu), 32 GB unified |

The Z170N's 1080 Ti runs with `--n-gpu-layers 99` (all layers offloaded) and `--parallel 1` for single-request throughput. The AGX Orin leverages its 32 GB unified memory to host the larger 35B model entirely on-GPU.

### llama-server Flags (Z170N Playbook)

The Ansible playbook `tune-z170n-coder.yml` configures the systemd service with these key flags:

- `--n-gpu-layers 99` — full GPU offload
- `--ctx-size {{ ctx_size }}` — configurable context window (24,576 per README)
- `--parallel 1` — single concurrent request
- `--jinja` — enable Jinja chat template
- `--chat-template-file {{ template_path }}` — custom template
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache for memory efficiency
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API identification

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Hostname | Port |
|---------|----------|------|
| Tier-0 (Router/3B) | `orin-nano` | `8085` |
| Tier-1 (Coder) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 (Strategist) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `800

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:43 AM EST.*
