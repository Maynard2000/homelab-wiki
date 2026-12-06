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

The heavyweight. A 32B (or larger) model with 24,576-token context, Flash Attention, and `--parallel 1` for sequential deep reasoning. Used for architecture decisions, Ansible playbook authoring, multi-file refactors, and root-cause analysis. The AGX Orin's 32 GB unified memory allows the model to run entirely on-GPU without PCIe transfers.

### Vision Endpoint (`agx-orin:8082`)

An on-demand systemd socket-activated service for `Qwen2.5-VL-7B`. It spins up only when an image analysis request arrives, then shuts down — saving VRAM for the primary strategist model.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy_tier0_router.yml` | `orin-nano` | Creates `/opt/llama.cpp/build` and `/opt/models`, unarchives precompiled ARM64 SM87 binaries, downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from HuggingFace |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Downloads `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (~9 GB) via Python `urllib`, notifies `llama-server` service to restart |
| `deploy-orin-llm.yml` | `agx-orin` | Creates a 16 GB NVMe swapfile for memory headroom, builds/deploys CUDA-enabled llama-server, downloads 32B model |

All playbooks run with `become: true` (root), target user `maynard`, and store models under `/opt/models`.

### Service Configuration

Each `llama-server` instance runs as a **systemd unit** (`llama-server.service`) configured as `enabled` (starts on boot). Key runtime parameters:

- **Context size:** 24,576 tokens (Tier-1 and Tier-2)
- **KV cache quantization:** `q8_0` (reduces memory pressure)
- **Flash Attention:** enabled on AGX Orin
- **Parallelism:** `--parallel 1` on Tier-2 (single sequential stream for deep reasoning)

### Request Flow (End-to-End)

```
User Prompt
    │
    ▼
router_triage.py ──► orin-nano:8085 (Tier-0, 3B model)
    │                    returns: CHAT | CODE | STRATEGY
    │
    ├─ CHAT ──────────► orin-nano:8085 (handled locally)
    ├─ CODE ──────────► Z170N:8080 (Tier-1, 14B Coder)
    └─ STRATEGY ──────► agx-orin:8080 (Tier-2, 32B+)
```

The router uses **keyword heuristics first** (e.g., `@32b`, `@strategist`, `@14b`, `@tactician`), then falls back to the 3B model's classification with a 2.5-second timeout. If the model is unreachable, it defaults to `STRATEGY` for complex keywords or `CODE` otherwise.

### Client Configuration (`config.py`)

The Python client resolves endpoints via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Tier-0 triage |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 coding |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 strategy |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision on-demand |

### Infrastructure Profile & Drift Detection

`profile_infra.yaml` maintains a **defined vs. detected** state for each node. The system compares operator-authored intent (defined) against machine-observed reality (detected via discovery). Currently, all three nodes report **zero drift** — the running services match the declared configuration. The profile tracks loaded models per port (e.g., `:8080 -> qwen2.5-coder-14b` on Z170N, `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS` on AGX Orin).

### Edge & Gateway Layer

Raspberry Pi nodes (`pihole`, `appliance`, `pi4-worker-01`) handle DNS (Pi-hole), reverse proxying (Caddy), and Tailscale Serve for HTTPS gateway access from mobile devices. These sit at the network edge, forwarding LLM requests to the appropriate tier over the local network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:38 UTC.*
