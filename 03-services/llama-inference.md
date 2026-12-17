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

| Trigger | Result |
|---------|--------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, ≥601 chars | STRATEGY |
| Keywords: architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd | STRATEGY |
| Keywords: hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, service, node, gpu | CODE |
| ≤4 words with no known target | CHAT |
| Fallback (3B model call) | Model decides |

If the 3B model call times out or fails, the router falls back to a final keyword check and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Aliases

| Host | Model Identifier | Path / Alias |
|------|-----------------|--------------|
| `orin-nano` | Qwen2.5-3B-Instruct | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | alias `qwen2.5-coder-14b` |
| `agx-orin` | Qwen4-35B-A3B | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Environment Variables (`config.py`)

All URLs are constructed from environment variables with sensible defaults:

- **`ROUTER_URL`** → `http://orin-nano.home:8085/v1`
- **`ORIN_LLM_URL`** → `http://agx-orin.home:8080/v1`
- **`Z170N_LLM_URL`** → `http://z170n.home`
- **`VISION_URL`** → `http://agx-orin.home:8082/v1/chat/completions`
- **`STT_URL`** → `http://orin-nano.home:8001/v1/audio/transcriptions`
- **`TTS_URL`** → `http://orin-nano.home:8880/v1/audio/speech`
- **`RAG_URL`** → `http://agx-orin.home:8002`
- **`MAPPER_URL`** → `http://orin-nano.home:8003`

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional inference endpoints beyond the core three.

### llama-server Flags (Z170N Playbook)

The Ansible playbook `tune-z170n-coder.yml` manages the systemd unit with these key flags:

| Flag | Value | Purpose |
|------|-------|---------|
| `--n-gpu-layers` | 99 | Offload all layers to GPU |
| `--ctx-size` | 24,576 | Context window size |
| `--parallel` | 1 | Single concurrent request |
| `--jinja` | — | Enable Jinja chat template |
| `--cache-type-k` | q8_0 | 8-bit quantized KV cache (K) |
| `--cache-type-v` | q8_0 | 8-bit quantized KV cache (V) |
| `-fa on` | — | Flash Attention enabled |
| `--alias` | qwen2.5-coder-14b | Model alias for API |

## 3. Deployment & Wiring

### Ports & Services

| Host | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Triage Router | 8085 | router service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | Vision (on-demand) | 8082 | socket-activated |
| `agx-orin` | Raphael RAG | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

### Systemd Unit (Z170N)

The `tune-z170n-coder.yml` playbook deploys a systemd service with:

- **Type:** `simple`
- **User:** templated via `{{ service_user }}`
- **Restart policy:** `always` with 5-second delay
- **WantedBy:** `multi-user.target`
- **Handler:** `Restart llama-server` triggers `daemon_reload: true` + `state: restarted` on config changes

### Ansible Playbooks

- **`lab-runner/playbooks/tune-z170n-c

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:23 PM EST.*
