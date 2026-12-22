# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration entries:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's defined roles, services, and drift status. The inventory (`inventory.json`) provides machine-observed reality — hostname, IP, hardware specs, OS, and online status — refreshed by discovery. The `profile_infra.yaml` uses a three-state semantic model:

- **[Defined](/glossary#defined)**: operator-authored intent (authoritative).
- **[Detected](/glossary#detected)**: machine-observed reality (read-only, refreshed by discovery).
- **[Future](/glossary#future)**: planned work (excluded from drift calculations).

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers re-indexing when they change, keeping the RAG knowledge base synchronized with infrastructure state.

## Deployment & Wiring

Each inference tier runs a `llama-server` instance managed by systemd. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server | 8080 | — |

All three inference services are in `enabled` state and detected as `running` with zero drift. The loaded models match intent:

- **`agx-orin`**: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080
- **`maynard-Z170N-Gaming-5`**: `qwen2.5-coder-7b` on port 8080
- **`orin-nano`**: Qwen2.5-3B-Instruct on port 8085 (router role)

The `orin-nano` node also hosts auxiliary services — speech-to-text (port 8001), text-to-speech (port 8880), and a network mapper (port 8003) — making it the edge-AI workhorse beyond simple triage.

The control plane on `ai-master` communicates with all tiers over the LAN. The `lab-runner` codebase includes `runner.py` (main execution loop), `web.py` (web interface), and the wiki curation tools (`curate_wiki.py`, `_wiki_planner.py`). An `EXTRA_LLM_NODES` environment variable allows dynamic registration of additional inference endpoints via JSON, parsed by `get_extra_llm_nodes()` in `config.py`.

The `profile_infra.yaml` references the IaC repo at `~/homelab-iac` with an inventory snapshot dated 2026-12-03. All nodes use `systemd` as their init system (except Alpine-based nodes using `openrc`). Docker is enabled on `ai-master`, `orin-nano`, and `agx-orin`, but the inference servers run as bare-metal systemd services rather than containers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. The bottleneck that determines which model size a node can serve. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before the LLM generates a response. |
| **TTLA

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:20 AM EST.*
