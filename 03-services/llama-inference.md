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
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | — | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, health, deploy, git, restart, service, gpu | `CODE` |
| Short prompt (≤4 words), no known targets | — | `CHAT` |
| Fallback (3B model call) | — | Model decides |

If the 3B model call times out or fails, the router falls back to keyword matching and defaults to `STRATEGY` if strategy triggers are present, otherwise `CODE`.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|---|---|---|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model identifiers are also configurable:

- **Tier-0:** `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `Z170N_MODEL` → `qwen2.5-coder-7b`
- **Tier-2:** `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile declares each node's role, services, and loaded models:

| Node | Role | Key Services |
|---|---|---|
| `orin-nano` | Tier-0 triage + edge | llama-server `:8085`, STT `:8001`, TTS `:8880` |
| `maynard-Z170N-Gaming-5` | Tier-1 fast tactician | llama-server `:8080` (qwen2.5-coder-7b) |
| `agx-orin` | Tier-2 deep strategist | llama-server `:8080`, RAG `:8002`, Qdrant `:6333` |

The `agx-orin` node also defines a **vision model** (`:8082`) as an on-demand systemd socket service running `Qwen2.5-VL-7B`.

## 3. Deployment & Wiring

### Systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` systemd unit. Key flags:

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

| Flag | Purpose |
|---|---|
| `--n-gpu-layers 99` | Offload all layers to GPU |
| `--ctx-size` | Context window (24,576 tokens) |
| `--cache-type-k/v q8_0` | 8-bit quantized KV cache |
| `-fa on` | Flash Attention enabled |
| `--parallel 1` | Single concurrent request |
| `--jinja` | Use Jinja chat template |

The service uses `Restart=always` with `RestartSec=5` and is triggered via `WantedBy=multi-user.target`. The Ansible handler `Restart llama-server` performs a `daemon_reload` and `state: restarted` on template changes.

### Port

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:28 PM EST.*
