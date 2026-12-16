# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a bare-metal `llama-server` on port 8080 running `qwen2.5-coder-7b`.

The `inventory.json` file provides machine-discovered facts (OS, RAM, GPU, Docker availability, last-seen timestamps) that feed into drift detection. The `profile_infra.yaml` compares **defined** intent against **detected** reality to surface configuration drift.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API. The `lab-runner` control plane on `ai-master` calls these endpoints directly via HTTP — no message queue or broker is involved.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Each inference server runs as a dedicated systemd unit (`llama-server.service`, `raphael-rag.service`, `qdrant.service`) with `state: enabled` in the infrastructure profile, meaning they start on boot. The `orin-nano` and `agx-orin` nodes also run Docker for containerized services alongside bare-metal systemd units.

### Infrastructure as Code

The `homelab-iac` repository maintains the authoritative state:

- **`inventory.json`** — machine-discovered node facts (auto-refreshed by discovery probes).
- **`profile_infra.yaml`** — operator-authored intent: roles, services, expected state.
- **`config.py` + `.env`** — runtime configuration for `lab-runner`, loaded via `python-dotenv`.

Drift is computed by comparing `defined` (intent) vs. `detected` (reality) fields in the profile. Currently, `agx-orin` shows drift (`defined: active`, `detected: unreachable`), while `maynard-Z170N-Gaming-5` and `orin-nano` report no drift.

### Request Flow

1. A prompt arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` assesses whether Tier-0 can handle the request.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint (Tier-0 on `:8085`, Tier-1 on `:8080` at `z170n.home`, or Tier-2 on `:8080` at `agx-orin.home`).
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for running large language models. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:48 AM EST.*
