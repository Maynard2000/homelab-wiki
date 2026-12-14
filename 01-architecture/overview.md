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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` JSON environment variable, allowing additional inference backends to be registered at runtime without config file edits.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For the three AI tiers:

- **`agx-orin`** — defined roles: `tier-2-deep-strategist`, `edge-ai-worker`. Services: `qdrant` (port 6333), `raphael-rag` (port 8002), `llama-server` (port 8080). Current drift: **present** (node unreachable as of last snapshot).
- **`maynard-Z170N-Gaming-5`** — defined roles: `tier-1-fast-tactician`, `bare-metal-inference`. Service: `llama-server` (port 8080, running `qwen2.5-coder-7b`). Drift: **none**.
- **`orin-nano`** — registered and online. Runs the Tier-0 model and the router endpoint on port 8085.

## Deployment & Wiring

### Port Map

| Node | Port | Service | Unit |
|------|------|---------|------|
| `orin-nano` | 8085 | Router (Tier-0 triage) | — |
| `orin-nano` | 8001 | STT (speech-to-text) | — |
| `orin-nano` | 8003 | Mapper | — |
| `orin-nano` | 8880 | TTS (text-to-speech) | — |
| `maynard-Z170N` | 8080 | llama-server (Tier-1) | `llama-server.service` |
| `agx-orin` | 6333 | Qdrant vector DB | `qdrant.service` |
| `agx-orin` | 8002 | raphael-rag | `raphael-rag.service` |
| `agx-orin` | 8080 | llama-server (Tier-2) | `llama-server.service` |

All inference nodes use **systemd** for service management. The `llama-server` units are enabled on both `maynard-Z170N-Gaming-5` and `agx-orin`. The `raphael-rag` and `qdrant` services on `agx-orin` are also systemd-enabled.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space for the chosen tier.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` | ARM (AGX Orin) | 30 GB | Orin nvgpu |

The `agx-orin` currently shows **offline** status in `inventory.json` (last seen 2026-12-11), which aligns with the drift flag in `profile_infra.yaml`. When online, it serves the largest model (`Qwen4-35B-A3B` in a two-part GGUF split) plus the RAG and vector-store services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights during inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:35 PM EST.*
