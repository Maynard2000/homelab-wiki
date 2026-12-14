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
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate `llama-server` endpoint.

**Classification heuristics (priority order):**

| Rule | Result |
|------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| ≤4 words, no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model classification call | Model decides |
| Final fallback if model unreachable | `STRATEGY` if keywords match, else `CODE` |

## 2. Configuration & Components

### `config.py` — Central Endpoint Registry

All service URLs and model paths are defined in `config.py` and overridable via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep model |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable:

- **Tier-0:** `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `Z170N_MODEL` → `qwen2.5-coder-7b`
- **Tier-2:** `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Tier-1 systemd Unit (Z170N)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd service with these key flags:

| Flag | Value |
|------|-------|
| `--n-gpu-layers` | `99` (all layers on GPU) |
| `--ctx-size` | `24,576` |
| `--parallel` | `1` |
| `--jinja` | enabled |
| `--cache-type-k` / `--cache-type-v` | `q8_0` |
| `-fa` | `on` (Flash Attention) |
| `--alias` | `qwen2.5-coder-14b` |

The service uses `Restart=always` with `RestartSec=5` and triggers a handler (`daemon_reload: true`, `state: restarted`) on config changes.

### Tier-2 (AGX Orin)

Per `profile_infra.yaml`, `agx-orin` runs `llama-server.service` on port `8080` with `Qwen4-35B-A3B-UD-IQ4_XS` loaded. It also hosts `qdrant.service` (port `6333`) for vector storage and `raphael-rag.service` (port `8002`) for retrieval-augmented generation. A vision model (`Qwen2.5-VL-7B`) is available on-demand via systemd socket activation on port `8082`.

## 3. Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
| `agx-orin` | `8002` | RAG service |
| `agx-orin` | `6333` | Qdrant vector DB |

### Ansible Playbooks

- **`z170n.yml`** — Deploys and configures the Tier-1 `llama-server` systemd unit on the Z170N box.
- **`tune-z170n-coder.yml`** — Manages the coder model service with full flag configuration and restart handlers.

Both playbooks use Jinja2 templating (`{{ llama_bin }}`, `

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:26 AM EST.*
