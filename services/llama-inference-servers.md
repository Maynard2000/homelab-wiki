# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Tier | Host | Hardware | Model | Port | Role |
|------|------|----------|-------|------|------|
| **Tier-0 (Router)** | `orin-nano` | NVIDIA Jetson Orin Nano | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | `8085` | Fast triage / classification |
| **Tier-1 (Fast Tactician)** | `maynard-Z170N-Gaming-5` | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) | `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` | `8080` | Coding, tool-calling, log compression |
| **Tier-2 (Deep Strategist)** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB unified RAM) | `Qwen2.5-32B-Instruct-Q4_K_M.gguf` (profile shows `Qwen4-35B-A3B` loaded) | `8080` | Architecture, root-cause diagnosis, multi-file surgery |
| **Vision (on-demand)** | `agx-orin` | Same as Tier-2 | `Qwen2.5-VL-7B` | `8082` | Image/vision tasks via systemd socket activation |

All three tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — in under 2.5 seconds. This keeps expensive models free for work that actually needs them.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

A 14B coding-specialist model running on a dedicated GPU. It handles single-file scripts, shell commands, syntax fixes, git operations, and any task tagged as `CODE` by the router. The 1080 Ti's 11 GB VRAM comfortably fits the Q4_K_M quantization (~9 GB).

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to run entirely on-GPU without PCIe transfer overhead.

### Vision — On-Demand VL Model (`agx-orin:8082`)

A `Qwen2.5-VL-7B` vision-language model deployed via systemd socket activation on the AGX Orin. It spins up only when an image or vision task arrives, then shuts down to free memory for the primary Tier-2 model.

---

## 3. How It Works End-to-End

### A. Request Routing & Escalation (`router_triage.py`)

The router script implements a **three-stage classification pipeline**:

1. **Explicit overrides** — If the prompt contains `@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@35b`, `@strategist`, or `@think`, the tier is assigned immediately without any model call.
2. **Keyword heuristics** — A set of trigger words maps prompts to tiers without hitting the LLM:
   - **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
   - **CODE triggers:** `hardware`, `ram`, `motherboard`, `spec`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `discover`, `service`, `node`, `gpu`, `display`, `result`, `detail`, `show`, `output`, `list`
   - Prompts ≥ 601 characters are auto-escalated to STRATEGY.
3. **LLM fallback** — If no keyword match fires, the prompt (truncated to 500 chars) is sent to the Tier-0 model at `orin-nano:8085` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. If the LLM call times out (2.5 s) or fails, the script falls back to keyword matching with a default of `CODE`.

### B. Configuration & Endpoints (`config.py`)

All backend URLs are centralized in `config.py` and overridable via `.env`:

| Config Variable | Default Value | Purpose |
|----------------|---------------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage on orin-nano |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model (on-demand) |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | RAG retrieval service |

### C. Deployment via Ansible

Each tier is provisioned by a dedicated playbook:

**Tier-0 (`deploy_tier0_router.yml`):**
- Targets `orin-nano`, runs as `become: true`
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`)
- Unarchives precompiled ARM64 SM87 `llama-server` binaries from `/tmp/llama-bin-orin.tar.gz`
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace (`Qwen/Qwen2.5-3B-Instruct-GGUF`)
- Serves on port `8085`

**Tier-1 (`z170n.yml`):**
- Targets `maynard-Z170N-Gaming-5`
- Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) from `bartowski/Qwen2.5-Coder-14B-Instruct-GGUF` on HuggingFace
- Uses a Python download script with a size guard (skips if file already exists and exceeds 1 GB)
- Notifies `Restart llama-server` handler on model change
- Runs with 24,576-token context and `q8_0` KV cache quantization

**Tier-2 (`deploy-orin-llm.yml`):**
- Targets `agx-orin`, runs as `become: true`
- Creates a **16 GB NVMe swapfile** at `/swapfile` for unified memory headroom (critical for fitting large models)
- Builds and deploys CUDA-enabled `llama-server` to `/opt/llama.cpp`
- Downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf` from `bartowski/Qwen2.5-32B-Instruct-GGUF`
- Configures 24,576-token context, Flash Attention, `--parallel 1`
- Serves on port `8080` via `llama-server.service` systemd unit

### D. Infrastructure Profile & Drift Detection (`profile_infra.yaml`)

The `profile_infra.yaml` file maintains a **defined vs. detected** state model for each node:

- **Defined** — Operator-authored intent (what Ansible declares)
- **Detected** — Machine-observed reality (what discovery finds running)
- **Future** — Planned work excluded from drift calculations

For example, `agx-orin` is defined to run `Qwen2.5-32B-Instruct` but the detected state shows `Qwen4-35B-A3B-UD-IQ4_XS` actually loaded — a model upgrade that hasn't been reflected in the playbook yet. The drift field currently reports `none` because the profile tracks service presence rather than exact model identity.

### E. Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──keyword match──▶ tier assignment
    │                                    │
    │ (no match)                        │
    ▼                                    │
Tier-0 (orin-nano:8085)                 │
  Qwen2.5-3B → CHAT/CODE/STRATEGY       │
    │                                    │
    ▼                                    ▼
  CHAT ──────────────────────▶ Tier-1 or Tier-0 handles directly
  CODE ──────────────────────▶ Tier-1 (maynard:8080, 14B Coder)
  STRATEGY ──────────────────▶ Tier-2 (agx-orin:8080, 32B+)
                                │
                                ▼ (if image detected)
                              Vision (agx-orin:8082, socket-activated)
```

All tiers speak the same OpenAI-compatible API, so the client code only needs to swap the base URL — no other changes required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:35 UTC.*
