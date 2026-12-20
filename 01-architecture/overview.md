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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models** as authoritative intent. It tracks drift between defined and detected state. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status block records the loaded model as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

Additional services on `orin-nano` include:

- **STT** (speech-to-text) on port 8001
- **TTS** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Router** on port 8085

The `config.py` also supports an `EXTRA_LLM_NODES` environment variable (JSON array) for dynamically adding inference backends beyond the three fixed tiers.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service | Unit |
|------|------|---------|------|
| `agx-orin` (`192.168.1.42`) | 6333 | Qdrant vector DB | `qdrant.service` |
| `agx-orin` (`192.168.1.42`) | 8002 | raphael-rag | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | 8080 | llama-server (Tier-2) | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | 8085 | Router (Tier-0) | — |
| `orin-nano` (`192.168.1.41`) | 8001 | STT | — |
| `orin-nano` (`192.168.1.41`) | 8880 | TTS | — |
| `orin-nano` (`192.168.1.41`) | 8003 | Mapper | — |
| `maynard` (`192.168.1.40`) | 8080 | llama-server (Tier-1) | — |

All three GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `maynard` node runs bare-metal (no Docker), while both Jetsons have Docker available but run inference natively.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint (or the Tier-0 router on `orin-nano:8085`).
6. For knowledge-augmented prompts, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved context.

### Drift Detection

`profile_infra.yaml` maintains a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

When `agx-orin` is unreachable, drift is flagged as `present` — the defined state says `active`, but detection cannot confirm it. This feeds into the homelab's monitoring and reconciliation workflows.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` and `inventory.json` as the source of truth. The `lab-runner` tools (including `_wiki_planner.py`) reference these files for automated wiki generation and service discovery. Playbooks watch specific files (`config.py`, `router_triage.py`, `profile_infra.yaml`) for changes and trigger re-evaluation of architecture state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:12 PM EST.*
