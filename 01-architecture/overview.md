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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF path | Tier-2 model file |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model file |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's defined roles, services, and drift status. The three AI nodes carry these defined roles:

- **`agx-orin`**: `tier-2-deep-strategist`, `edge-ai-worker`
- **`maynard-Z170N-Gaming-5`**: `tier-1-fast-tactician`, `bare-metal-inference`
- **`orin-nano`**: Tier-0 triage and auxiliary services

The `profile_infra.yaml` also records **drift** — the difference between defined intent and detected reality. For example, `agx-orin` currently shows `drift: present` with status `unreachable` (last seen offline), while `maynard-Z170N-Gaming-5` shows `drift: none` with `qwen2.5-coder-7b` actively loaded on port 8080.

## Deployment & Wiring

### Service Ports

Each node runs `llama-server` (or equivalent) as a systemd service. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | — |

All inference services expose OpenAI-compatible `/v1/chat/completions` endpoints, allowing `lab-runner` to use a single client library across tiers.

### Systemd & Init

All three AI nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node runs three persistent services (llama-server, raphael-rag, qdrant), while `maynard-Z170N-Gaming-5` runs a single bare-metal llama-server instance (no Docker).

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` trims context to fit the target model's window.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. RAG context is fetched from `raphael-rag` (port 8002) on `agx-orin` when knowledge retrieval is required.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` as the authoritative intent file. The `lab-runner` tools (including `_wiki_planner.py`) reference this profile alongside `inventory.json` for automated discovery and drift detection. Playbook slugs like `architecture/01-overview.md` and `services/llama-inference-servers.md` define structured deep-dive pages that track changes to `config.py`, `router_triage.py`, and `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A model file format optimized for `llama.cpp` inference. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground the model's answers. |
| **Q

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:11 AM EST.*
