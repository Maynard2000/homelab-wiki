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

The `profile_infra.yaml` file in `homelab-iac` defines each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with three enabled services: `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with a single `llama-server` service on port 8080 running `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each inference node exposes a `llama-server` instance. The port map across the architecture:

| Node | Port | Service |
|------|------|---------|
| `orin-nano` | 8085 | Router (Tier-0 triage) |
| `orin-nano` | 8001 | STT (speech-to-text) |
| `orin-nano` | 8880 | TTS (text-to-speech) |
| `orin-nano` | 8003 | Mapper |
| `maynard-Z170N` | 8080 | Tier-1 inference |
| `agx-orin` | 8080 | Tier-2 inference |
| `agx-orin` | 6333 | Qdrant vector DB |
| `agx-orin` | 8002 | Raphael RAG API |

### Systemd Units

All inference and auxiliary services run as **systemd** units. From `profile_infra.yaml`, the defined units are:

- `llama-server.service` — present on all three GPU nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`), state: `enabled`.
- `qdrant.service` — on `agx-orin`, state: `enabled`.
- `raphael-rag.service` — on `agx-orin`, state: `enabled`.

### Drift Detection

The `profile_infra.yaml` tracks three states per node: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected. Currently:

- `maynard-Z170N-Gaming-5`: **no drift** — detected roles and services match defined intent.
- `agx-orin`: **drift present** — defined as `active` but detected as `unreachable` (last seen 2026-12-11). The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, matching the defined intent, but the node is offline.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin` queries Qdrant for relevant context before inference.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator-defined intent). The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers wiki regeneration when changes are detected, keeping documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size; larger models need more VRAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:45 PM EST.*
