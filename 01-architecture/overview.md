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
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each inference node runs a `llama-server` systemd unit. The service map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | qdrant | 6333 | qdrant.service |

Note that Tier-0 uses port **8085** (not 8080) to avoid conflicts with other services on `orin-nano`. Tier-1 and Tier-2 both use port 8080 on their respective hosts.

### Systemd & State Management

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and compares **defined** intent against **detected** reality. Drift is flagged when detected state diverges from defined state — for example, `agx-orin` currently shows `drift: present` with status `unreachable` (last seen offline), meaning its services are defined but not currently responding.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` as the authoritative intent file. Node endpoints are resolved via `${INVENTORY.<hostname>.<field>}` references against `inventory.json`, which is auto-discovered and updated with timestamps. The `lab-runner` tools directory includes `_wiki_planner.py` which defines wiki page slugs mapped to RAG queries and watched files — for instance, the architecture overview page watches `profile_user.yaml`, `README.md`, and `config.py` for changes, triggering re-indexing.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the conversation.
5. The request is dispatched to the appropriate `llama-server` endpoint via HTTP.
6. RAG context is fetched from `raphael-rag` on `agx-orin` when knowledge retrieval is needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4-bit precision, reducing memory usage at some quality cost. |
| **Tier-0 / Tier-1 / Tier-2** | The three levels of the asymmetric architecture: Tier-0 is lightweight triage, Tier-1 is mid

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:10 AM EST.*
