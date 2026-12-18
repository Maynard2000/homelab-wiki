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

| Trigger | Result |
|---------|--------|
| `@router`, `@3b` | `CHAT` |
| `@14b`, `@tactician` | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, len ≥ 601 | `STRATEGY` |
| Keywords: architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd | `STRATEGY` |
| Keywords: hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, service, node, gpu | `CODE` |
| ≤ 4 words with no known target | `CHAT` |
| Fallback (3B model call) | Model decides |

If the 3B model call times out or fails, the router falls back to keyword matching and defaults to `CODE` if no strategy triggers are found.

### Additional Services on `agx-orin`

Beyond the primary inference tier, `agx-orin` also hosts:

- **Raphael RAG** (`:8002`) — retrieval-augmented generation service.
- **Qdrant** (`:6333`) — vector database for embeddings.
- **Vision model** (`:8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All host addresses, ports, and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable:

- `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- `Z170N_MODEL` → `qwen2.5-coder-7b`
- `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` objects for dynamic node discovery.

### Hardware Profiles (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

| Node | Role | Drift |
|------|------|-------|
| `orin-nano` | Tier-0 router, STT/TTS | active |
| `maynard-Z170N-Gaming-5` | Tier-1 fast tactician | none |
| `agx-orin` | Tier-2 deep strategist | present (unreachable) |

`agx-orin` currently shows drift—defined as active but detected as unreachable—indicating a connectivity or power-state issue that needs resolution.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `llama-server` on `maynard-Z170N-Gaming-5` is managed via a systemd unit deployed by the `tune-z170n-coder.yml` Ansible playbook. Key flags:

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

- **`--n-gpu-layers 99`** — offloads all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- **`--ctx-size`** — set to `24,576` tokens per the homelab-iac README.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit within VRAM constraints.
- **`-fa on`** — enables Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request to avoid VRAM pressure.
- **`Restart=

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:14 AM EST.*
