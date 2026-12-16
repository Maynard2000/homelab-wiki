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
|----------|----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status: unreachable). `maynard-Z170N-Gaming-5` shows `drift: none` with `qwen2.5-coder-7b` confirmed running on port 8080.

The `inventory.json` is the machine-observed truth — refreshed by discovery — and feeds into `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

## Deployment & Wiring

### Service Ports

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` (`192.168.1.41`) | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |

All inference nodes run **systemd** units. The `agx-orin` services (`qdrant.service`, `raphael-rag.service`, `llama-server.service`) are declared `enabled` in `profile_infra.yaml`. The Tier-1 node (`maynard-Z170N-Gaming-5`) runs bare-metal inference without Docker (`docker: false` in inventory), while `agx-orin` and `orin-nano` both have Docker available.

### Model Loading

- **Tier-2** (`agx-orin`): Loads a multi-part GGUF — `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — from `/opt/models/UD-IQ4_XS/`. The 30 GB unified memory accommodates the 35B-parameter MoE model at IQ4_XS quantization.
- **Tier-1** (`maynard-Z170N-Gaming-5`): Runs `qwen2.5-coder-7b` on the GTX 1080 Ti (11 GB VRAM). Detected state confirms active inference.
- **Tier-0** (`orin-nano`): Serves `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from `/opt/models/`. The Orin NX's 15.3 GB unified memory comfortably fits the 3B model plus routing overhead.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window tokens.
5. The request is dispatched to the appropriate `llama-server` endpoint (port 8080 on `agx-orin` or `maynard-Z170N-Gaming-5`, or port 8085 on `orin-nano` for router-level inference).
6. For knowledge-augmented responses, `raphael-rag` (port 8002) queries Qdrant (port 6333) on `agx-orin`.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` with three-state semantics: **defined** (operator intent), **detected** (machine-observed), and **future** (planned). Drift is calculated by comparing defined vs. detected states. Currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N-Gaming-5` has no drift.

Future roles planned in the profile include `vision-inference` and `ml-offload` on `agx-or

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:05 PM EST.*
