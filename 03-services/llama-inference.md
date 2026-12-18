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
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Short-prompt heuristic** — ≤4 words with no known target names → CHAT.
- **Fallback** — if the 3B model call times out or fails, the router defaults to STRATEGY if strategy triggers are present, otherwise CODE.

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N playbook (`tune-z170n-coder.yml`) defines the canonical service template:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24,576` | Context window size |
| `--parallel` | `1` | Single concurrent request |
| `--cache-type-k/v` | `q8_0` | Quantized KV cache |
| `-fa on` | enabled | Flash Attention |
| `--jinja` | enabled | Jinja chat template |
| `--alias` | model name | Model identifier |

The service uses `Restart=always` with `RestartSec=5` for resilience and runs under a dedicated `service_user`.

### Model Paths & Environment

Configuration is centralized in `config.py`, which loads from `.env`:

| Variable | Default | Notes |
|----------|---------|-------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model (split GGUF) |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for drift monitoring:

- **`agx-orin`** — defined as `tier-2-deep-strategist` + `edge-ai-worker`; runs `llama-server` on `:8080`, `qdrant` on `:6333`, and `raphael-rag` on `:8002`. Currently detected as **unreachable** (drift: present).
- **`maynard-Z170N-Gaming-5`** — defined as `tier-1-fast-tactician`; detected running `qwen2.5-coder-7b` on `:8080` (drift: none).
- **`orin-nano`** — registered and active; hosts the router and edge services.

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
| `agx-orin` | `8002` | Raphael RAG |
| `agx-orin` | `6333` | Qdrant vector DB |

### Systemd & Ansible

The Z170N service is managed via `tune-z170n-coder.yml` (Ansible playbook). Key deployment steps:

1. Template the systemd unit file with `ExecStart` pointing to the `llama-server` binary, model path, and tuned flags.
2. Set `After=network.target` and `WantedBy=multi-user.target`.
3. Use a handler (`Restart llama-server`) that triggers `daemon_reload

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:57 PM EST.*
