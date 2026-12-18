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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables and their defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/…` | Speech-to-text service |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech service |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Network mapper service |

The `config.py` also supports an `EXTRA_LLM_NODES` variable (JSON array of `{id, url}` objects) for adding additional inference backends without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as the source of truth for node IPs, hardware specs, and service definitions. The profile tracks three state dimensions per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The port map across the architecture:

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

### Systemd & State

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares each service with a `state: enabled` flag, meaning the units are configured to start on boot. The `maynard-Z170N-Gaming-5` node runs bare-metal (Docker is `false` in inventory), while both Jetson nodes have Docker available but run inference natively.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space before dispatch.
5. The request hits the target node's `/v1/chat/completions` endpoint.
6. RAG context is fetched from `raphael-rag` (port 8002) on `agx-orin` when knowledge retrieval is needed.

### Drift & Monitoring

The `profile_infra.yaml` currently shows **drift: present** on `agx-orin` — its defined state is `active` but detected state is `unreachable` (last seen offline since 2026-12-11). The `maynard-Z170N-Gaming-5` and `orin-nano` nodes show **drift: none**, with detected models matching defined intent. The wiki planner (`_wiki_planner.py`) watches `config.py`, `router_triage.py`, and `profile_infra.yaml` for changes, triggering RAG re-indexing when architecture-relevant files are modified.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. The hard ceiling for model size on a given card. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the LLM can answer with up-to-date or domain-specific context. |
| **TTLA / TLA** | Three-Letter Acronym — shorthand like "RAG" or "VRAM" used as a compact label for a concept. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. Manages which services start at boot and restarts them on failure. |
| **GGUF** | A file format for

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:12 PM EST.*
