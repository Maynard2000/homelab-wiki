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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`.

### Model Identifiers

Each tier's model is declared as a constant in `config.py`:

| Constant | Model File / Identifier |
|----------|------------------------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model is a multi-part GGUF (two shards), stored under `/opt/models/UD-IQ4_XS/` on `agx-orin`. The Tier-0 model lives at `/opt/models/` on `orin-nano`. Tier-1 uses a short identifier resolved by `llama-server` on `maynard-Z170N-Gaming-5`.

### Service URLs

`config.py` defines the HTTP endpoints for every inference and auxiliary service:

| Service | URL Pattern | Host |
|---------|-------------|------|
| Tier-0 Router | `ROUTER_URL` | `orin-nano:8085` |
| Tier-2 LLM | `ORIN_LLM_URL` | `agx-orin:8080` |
| Tier-1 LLM | `Z170N_LLM_URL` | `z170n.home` |
| RAG API | `RAG_URL` | `agx-orin:8002` |
| Vision | `VISION_URL` | `agx-orin:8082` |
| STT | `STT_URL` | `orin-nano:8001` |
| TTS | `TTS_URL` | `orin-nano:8880` |
| Mapper | `MAPPER_URL` | `orin-nano:8003` |

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints, each requiring `id` and `url` keys. This allows dynamic scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** state (operator intent), **detected** state (machine-observed reality), and **future** state (planned work). Drift is calculated by comparing defined vs. detected. All three GPU nodes currently show `drift: none`, meaning the running services match the declared intent exactly.

Each node entry in `profile_infra.yaml` specifies:

- **Hardware specs**: model, architecture, [SoC](/glossary#soc), memory, accelerator, OS, init system, Docker availability.
- **Roles**: defined roles like `tier-2-deep-strategist`, `edge-ai-worker`, `bare-metal-inference`.
- **Services**: name, port, [systemd](/glossary#systemd) unit, and state (enabled/running).
- **Loaded models**: the actual [GGUF](/glossary#gguf) file currently resident in memory.

## Deployment & Wiring

### Ports & systemd Units

All three inference nodes run `llama-server` as a systemd service. The port assignments are:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | llama-server |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | LLM (Tier-1) | 8080 | llama-server |
| `agx-orin` | LLM (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | RAG API | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |
| `agx-orin` | Vision | 8082 | — |

All services on `agx-orin` are declared `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. The `qdrant.service` and `raphael-rag.service` units are independent systemd services, not containers, despite Docker being available on the node.

### Control Plane Wiring

The `lab-runner` on `ai-master` connects to each tier via the URLs defined in `config.py`. The routing flow is:

1. A request arrives at `lab-runner`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window tokens for the chosen tier.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. If RAG context is needed, `raphael-rag` on `agx-orin:8002` queries Qdrant at `agx-orin:6333`.

### Playbooks & Wiki Planning

The `_wiki_planner.py` tool in `lab-runner/tools/` defines a set of **subjects** — structured documentation targets with associated RAG queries, file watches, and slugs. Each subject maps to a wiki page and specifies which source files to monitor for changes. Key subjects include:

- **`architecture/01-overview.md`**: watches `inventory.json`, `profile_infra.yaml`, `config.py`.

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:24 PM EST.*
