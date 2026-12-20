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
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model single-word classification | varies |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py`, which reads from a `.env` file:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service URLs are also configured: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001` on `orin-nano`), `TTS_URL` (port `8880` on `orin-nano`), `RAG_URL` (port `8002` on `agx-orin`), and `MAPPER_URL` (port `8003` on `orin-nano`).

### Hardware Profiles

From `profile_infra.yaml`, each node's defined roles and services are tracked:

- **`agx-orin`**: Role `tier-2-deep-strategist`. Runs `llama-server` on port `8080`, `qdrant` on `6333`, and `raphael-rag` on `8002`. Currently loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`. Status shows drift (defined `active`, detected `unreachable`).
- **`maynard-Z170N-Gaming-5`**: Role `tier-1-fast-tactician`. Intel i7-6700K with NVIDIA GTX 1080 Ti. Runs `llama-server` on port `8080` with `qwen2.5-coder-7b`. Status: active, no drift.
- **`orin-nano`**: Runs the triage router on port `8085` and serves the 3B model for fast classification.

### Triage System Prompt

The `TRIAGE_SYSTEM` constant in `router_triage.py` instructs the 3B model to classify prompts into exactly one word:

- **CHAT**: greetings, thanks, simple conversational replies, no tools or multi-step planning.
- **CODE**: single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.
- **STRATEGY**: architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

## 3. Deployment & Wiring

### systemd Service (Z170N Tier-1)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd unit for the Z170N inference server. Key flags:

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

Notable settings: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k q8_0` and `--cache-type-v q8_0` use 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests to one. The service restarts automatically after 5 seconds on failure.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-s

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:28 PM EST.*
