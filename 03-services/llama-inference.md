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

- **`@`-mention overrides** take absolute priority. `@router` or `@3b` → `CHAT`; `@14b` or `@tactician` → `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` → `STRATEGY`.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, etc.) route to `CODE`.
- **Short prompts** (≤4 words) with no known target references default to `CHAT`.
- **Fallback**: if all heuristics are inconclusive, the 3B model is queried with a strict system prompt requiring a single-word answer. If the model call fails or times out, the default is `CODE` (unless strategy triggers are present, in which case `STRATEGY`).

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N (Tier-1) playbook (`tune-z170n-coder.yml`) illustrates the canonical service template:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--parallel 1` limits to a single concurrent request, `--cache-type-k q8_0` and `--cache-type-v q8_0` use quantized KV cache to save VRAM, and `-fa on` enables Flash Attention.

### Python Config (`config.py`)

The application layer resolves backend URLs via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable: `ORIN_NANO_MODEL` points to a GGUF file path (`/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`), `Z170N_MODEL` defaults to `qwen2.5-coder-7b`, and `ORIN_MODEL` references a multi-part GGUF (`UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`).

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional `{id, url}` objects, allowing dynamic expansion beyond the three core tiers.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node. Current drift status:

| Node | Defined | Detected | Drift |
|------|---------|----------|-------|
| `agx-orin` | active | unreachable | present |
| `maynard-Z170N-Gaming-5` | active | active | none |
| `orin-nano` | active | active | none |

`agx-orin` shows drift because its detected state is `unreachable` despite being defined as active. Its loaded model on `:8080` is `Qwen4-35B-A3B-UD-IQ4_XS`. The Z170N is running `qwen2.5-coder-7b` on `:8080` with no drift.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 (router/3B) | `orin-nano` | `8085` |
| Tier-1 (coder) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 (strategist) | `agx-orin` | `8080`

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:05 PM EST.*
