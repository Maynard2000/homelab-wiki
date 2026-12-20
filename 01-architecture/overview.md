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
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. It uses a three-state semantic model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. Its current drift status is `present` — the node is defined as active but detected as unreachable.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All three inference nodes use systemd for service management. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while both Jetson nodes and `ai-master` have Docker available.

### Request Flow

1. A request arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies the prompt and escalates to Tier-1 (`z170n.home:8080`) or Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` allocates context window tokens proportionally.
5. RAG context is fetched from `raphael-rag` (port 8002) backed by Qdrant (port 6333) on `agx-orin`.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-defined intent). The `_wiki_planner.py` tool in `lab-runner/tools/` watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers wiki regeneration when changes are detected. Playbooks reference `profile_infra.yaml` for node targeting and role-based task assignment.

### Drift Monitoring

`profile_infra.yaml` tracks drift per node. Currently:

- `maynard-Z170N-Gaming-5`: **no drift** — defined and detected states match.
- `orin-nano`: **registered**, active.
- `agx-orin`: **drift present** — defined as active but detected as unreachable (last seen 2026-12-11).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A binary file format for llama.cpp models. Quantized weights stored on disk. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before inference to ground the model's output. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is the smallest/fastest model for triage; Tier-2 is the largest/deepest model for complex reasoning. |
| **Asymmetric** | Each tier runs a different model size matched to its hardware — not a symmetric cluster of identical nodes.

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:30 PM EST.*
