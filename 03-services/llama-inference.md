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

- **`@`-mention overrides** take highest priority. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (hardware, status, logs, git, deploy, etc.) route to `CODE`.
- **Short prompts** (≤4 words) with no known target references default to `CHAT`.
- **Fallback** on timeout or error: defaults to `CODE` unless strategy triggers are found.

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N (Tier-1) service template from `tune-z170n-coder.yml` illustrates the standard pattern:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` quantizes KV cache to save VRAM, `-fa on` enables Flash Attention, and `--jinja` activates Jinja2 chat templates.

### Python Config (`config.py`)

The application layer resolves endpoints via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |

Model identifiers are also configurable: `ORIN_NANO_MODEL` points to the Qwen2.5-3B GGUF, `Z170N_MODEL` to `qwen2.5-coder-7b`, and `ORIN_MODEL` to the Qwen4-35B-A3B UD-IQ4_XS split GGUF.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for drift monitoring:

- **`agx-orin`**: Defined as `tier-2-deep-strategist` with `llama-server` on `:8080` and `raphael-rag` on `:8002`. Currently detected as **unreachable** (drift: present). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`**: Defined and detected as `tier-1-fast-tactician`. Running `qwen2.5-coder-7b` on `:8080`. Drift: none.
- **`orin-nano`**: Registered and hosts the router, STT, TTS, and mapper services.

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | llama-server (Tier-1) |
| `agx-orin` | `8080` | llama-server (Tier-2) |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `8002` | Raphael RAG |
| `agx-orin` | `6333` | Qdrant vector DB |

### Systemd & Ansible

Services are managed via Ansible playbooks (`z170n.yml`, `tune-z170n-coder.yml`).

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:01 PM EST.*
