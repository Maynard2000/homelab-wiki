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

- **`@`-mention overrides** — explicit user intent always wins.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `service`, `gpu` route to `CODE`.
- **Short-prompt guard** — prompts ≤4 words with no known target names default to `CHAT`.
- **Fallback** — if heuristics are inconclusive, the 3B model is called with a strict system prompt requiring a single-word answer.

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N (Tier-1) playbook (`tune-z170n-coder.yml`) illustrates the canonical service template:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24576` | Context window (tokens) |
| `--parallel` | `1` | Single concurrent request |
| `--cache-type-k/v` | `q8_0` | Quantized KV cache |
| `-fa` | `on` | Flash Attention enabled |
| `--jinja` | — | Jinja chat template support |
| `--alias` | `qwen2.5-coder-14b` | Model alias for API |

The service uses `Restart=always` with `RestartSec=5` for resilience, runs under a dedicated `service_user`, and is templated via Ansible variables (`{{ model_path }}`, `{{ bind_host }}`, `{{ bind_port }}`, `{{ ctx_size }}`, `{{ template_path }}`).

### Application Config (`config.py`)

The Python application layer resolves backend URLs from environment variables with sensible defaults:

| Variable | Default | Target |
|----------|---------|--------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). On `agx-orin`, Qdrant vector DB runs on port `6333` and the RAG service on port `8002`.

### Infrastructure Profile (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

| Node | Defined Role | Drift |
|------|-------------|-------|
| `orin-nano` | Tier-0 router | Active |
| `maynard-Z170N-Gaming-5` | Tier-1 tactician | None |
| `agx-orin` | Tier-2 strategist | Present (unreachable) |

The `agx-orin` node shows drift—defined as active but detected as unreachable—indicating it may be offline or network-disconnected at profile snapshot time.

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
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` | Raphael RAG |

### Systemd & Ansible

The Z170N deployment uses the `tune-z170n-coder.yml` playbook, which:

1. Templates the systemd unit file with host-specific variables.
2. Notifies a `Restart llama-server` handler on any change.
3. The handler runs `daemon_reload: true` followed by `state: restarted` to apply config changes without manual intervention.

The `z170n.yml` playbook handles broader host configuration including the llama-server port binding and GPU layer settings.

### Model Loading

Models are loaded at service start via the `-m` flag pointing to the GGUF file path. The `config.py` defaults reference:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:48 PM EST.*
