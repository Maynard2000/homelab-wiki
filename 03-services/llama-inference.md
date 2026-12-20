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

### Classification Heuristics

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mention | `@router`, `@3b` | `CHAT` |
| `@`-mention | `@14b`, `@tactician` | `CODE` |
| `@`-mention / length | `@32b`, `@35b`, `@think`, ≥601 chars | `STRATEGY` |
| Keyword | architect, refactor, playbook, systemd | `STRATEGY` |
| Keyword | hardware, status, deploy, git, rag | `CODE` |
| Short prompt (≤4 words, no known target) | — | `CHAT` |
| Fallback (3B model call) | single-word reply | varies |

If the 3B model call times out or fails, the router falls back to keyword matching; if no `STRATEGY` triggers are found, it defaults to `CODE`.

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|---|---|---|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model identifiers are also configurable:

- **Tier-0:** `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `Z170N_MODEL` → `qwen2.5-coder-7b`
- **Tier-2:** `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` objects for dynamic node registration.

### Infrastructure Profile (`profile_infra.yaml`)

The profile declares each node's roles, services, and drift status:

| Node | Defined Role | Key Services | Drift |
|---|---|---|---|
| `agx-orin` | tier-2-deep-strategist | llama-server `:8080`, raphael-rag `:8002`, qdrant `:6333` | present |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server `:8080` | none |
| `orin-nano` | edge gateway / triage | router `:8085`, STT `:8001`, TTS `:8880` | — |

The `agx-orin` node shows drift: its defined state is `active` but detected state is `unreachable`. Its loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS`. The `maynard-Z170N-Gaming-5` is fully aligned with no drift, running `qwen2.5-coder-7b` on port `8080`.

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` via a systemd unit:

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

[Install]
WantedBy=multi-user.target
```

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (the 1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — context window (24,576 tokens per the homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit larger contexts in VRAM.
- **`-fa

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:07 AM EST.*
