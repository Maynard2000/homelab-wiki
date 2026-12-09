# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Node | Hardware | Role |
|------|----------|------|
| `orin-nano` (`192.168.1.116`) | NVIDIA Jetson Orin Nano | Tier-0 Router |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K + GTX 1080 Ti | Tier-1 Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin (32 GB) | Tier-2 Deep Strategist |

### Service Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B triage) | `orin-nano` (`192.168.1.116`) | `8085` |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | `8080` |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.128`) | `8080` |
| Vision (on-demand) | `agx-orin` (`192.168.1.128`) | `8082` |
| STT (speech-to-text) | `orin-nano` (`192.168.1.116`) | `8001` |
| TTS (text-to-speech) | `orin-nano` (`192.168.1.116`) | `8880` |
| RAG service | `agx-orin` (`192.168.1.128`) | `8002` |
| Mapper | `orin-nano` (`192.168.1.116`) | `8003` |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

---

## 2. What Each Service Does in Plain English

### Tier-0 — Fast Triage Router (`orin-nano:8085`)

A lightweight 3B-parameter model (`Qwen2.5-3B-Instruct`) that answers one question: *"Which tier should handle this prompt?"* It returns a single word — `CHAT`, `CODE`, or `STRATEGY` — in under 2.5 seconds. The router uses a **two-pass approach**: first, keyword and length heuristics in `router_triage.py` (e.g., prompts ≥ 601 chars or containing "architect", "refactor", "ansible" auto-escalate to STRATEGY); if heuristics are inconclusive, it queries the 3B model with `max_tokens: 6` and `temperature: 0.0` for a deterministic classification. This keeps expensive models free for work that actually needs them.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5:8080`)

The workhorse for day-to-day operations. Runs `Qwen2.5-Coder-7B` (detected live; config defaults to `qwen2.5-coder-14b`) on a GTX 1080 Ti with 11 GB VRAM. Handles single-file coding, tool-calling, log compression, git operations, and status checks. Deployed via the `z170n.yml` Ansible playbook which compiles llama.cpp with CUDA support for the Pascal GPU.

### Tier-2 — Deep Strategist (`agx-orin:8080`)

The heavyweight. Currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS` (a multi-part GGUF split across two shards), replacing the originally deployed `Qwen2.5-32B-Instruct-Q4_K_M`. Handles architecture decisions, multi-file surgery, root-cause diagnosis, and complex system planning. The 32 GB unified memory on the AGX Orin allows large models that would never fit on discrete GPUs. A 16 GB NVMe swapfile (`/swapfile`) provides additional headroom.

### Vision — On-Demand (`agx-orin:8082`)

A `Qwen2.5-VL-7B` vision-language model served on port 8082 for image and screenshot analysis. Configured as a future/on-demand service in the profile, activated when visual context is needed.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

- **`deploy-orin-llm.yml`** targets `agx-orin`. It creates a 16 GB swapfile, ensures `/opt/models` exists, downloads the GGUF model (~19.8 GB), compiles llama-server from source with CUDA, and installs a `llama-server.service` systemd unit. Context size is set to **16384 tokens**.
- **`z170n.yml`** targets `maynard-Z170N-Gaming-5`. Configures llama.cpp with CUDA for the GTX 1080 Ti and deploys the Tier-1 model.

### Systemd & Ports

Each node runs `llama-server.service` as a systemd unit (enabled at boot). The service binds to port `8080` on both Tier-1 and Tier-2 nodes. The Tier-0 router on `orin-nano` binds to `8085`.

### Request Flow

1. **Client** sends a prompt to the orchestrator.
2. **`router_triage.py`** applies keyword heuristics first, then queries `orin-nano:8085` (Tier-0) if needed.
3. Based on the classification (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2), the request is forwarded to the appropriate backend's `/v1/chat/completions` endpoint.
4. The orchestrator's recent commit (`350d283`) added a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, improving multi-turn performance across tiers.

### Configuration (`config.py`)

All endpoints are defined as environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`

The `.env` file can override any of these without code changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:19 AM EST.*
