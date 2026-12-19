# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. Environment-specific overrides live in a `.env` file co-located with the module. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status `unreachable` vs. defined `active`). The `maynard-Z170N-Gaming-5` node shows zero drift — its detected state matches its defined intent exactly.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each requiring an `id` and `url` key. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd unit. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |

All three Jetson and desktop nodes run **Ubuntu** (22.04.5 LTS for Jetsons, 26.04.1 LTS for the desktop) with **systemd** as init. The `ai-master` control plane also runs Ubuntu 26.04.1 LTS with Docker enabled.

The `inventory.json` file serves as the single source of truth for node discovery. It is consumed by `profile_infra.yaml` via `${INVENTORY.<hostname>.<field>}` variable interpolation. The IaC repo lives at `~/homelab-iac`, and the lab-runner at `~/lab-runner`.

**Request flow:** A prompt arrives at `lab-runner` on `ai-master`. The capability gate evaluates complexity. Simple queries hit Tier-0 (`orin-nano:8085`). Coding tasks escalate to Tier-1 (`z170n.home:8080`). Deep reasoning or multi-step planning routes to Tier-2 (`agx-orin.home:8080`). The RAG pipeline on `agx-orin:8002` can augment any tier with retrieved context from Qdrant.

**Drift monitoring:** The `profile_infra.yaml` tracks three states per node — `defined` (operator intent), `detected` (observed reality), and `future` (planned work). Drift is computed as the delta between defined and detected. Currently `agx-orin` shows drift (offline vs. active), while `maynard-Z170N-Gaming-5` and `orin-nano` are clean.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **Asymmetric** | Architecture where each tier has different hardware capacity and runs a different-sized model, rather than identical nodes. |
| **Control plane** | The orchestration layer (`lab-runner` on `ai-master`) that routes requests, gates capabilities, and manages context budgets. |
| **Capability gate** | Logic (`capability_gate.py`) that decides whether a request can be handled at Tier-0 or

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:40 AM EST.*
