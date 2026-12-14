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
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `UD-IQ4_XS/Qwen4-35B-A3B-...gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints, each requiring an `id` and `url` key, parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |

### Systemd & Drift Detection

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` tracks a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Drift is computed by comparing `defined` vs. `detected`. For example, `agx-orin` currently shows `drift: present` because its detected status is `unreachable` (last seen offline on 2026-12-11), while its defined status is `active`. The `maynard-Z170N-Gaming-5` node shows `drift: none` — its detected state matches defined intent perfectly.

### Control Plane Wiring

The `lab-runner` on `ai-master` reaches each tier via FQDN:

1. **Tier-0** requests go to `ROUTER_URL` (`orin-nano.home:8085`). The router triage logic (`router_triage.py`) classifies the prompt and either answers locally or escalates.
2. **Tier-1** requests go to `Z170N_LLM_URL` (`z170n.home`, port 8080).
3. **Tier-2** requests go to `ORIN_LLM_URL` (`agx-orin.home:8080`).
4. **RAG context** is fetched from `RAG_URL` (`agx-orin.home:8002`), which queries Qdrant on port 6333.

SSH access uses `SSH_USER` (defaults to the current user or `ubuntu`) and a configured `SSH_KEY_PATH`. The `inventory.json` file serves as the single source of truth for node addresses, refreshed by discovery and consumed by both `config.py` and `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

### Additional Endpoints

Beyond inference, `orin-nano` hosts auxiliary AI services: speech-to-text on port 8001, text-to-speech on port 8880, and a mapper service on port 8003. The wiki host defaults to `orin-nano.home`. A PXE boot HTTP server is configurable via `PXE_HTTP_PORT` (default 8081) on localhost.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:32 PM EST.*
