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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment variables (loaded from `.env`) override defaults, making the system portable across environments.

### Model Identifiers

Each tier's model is declared as a constant in `config.py`:

| Variable | Model Path / Identifier |
|----------|------------------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model uses a **UD-IQ4_XS** quantization split across two [GGUF](/glossary#gguf) shards, reflecting the trade-off between model quality and the AGX Orin's 30 GB unified memory ceiling. The Tier-0 model uses **Q4_K_M** quantization for fast inference on constrained hardware.

### Service Endpoints

`config.py` defines the URL for every inference and auxiliary service:

| Service | URL Pattern | Node |
|---------|-------------|------|
| Router (Tier-0) | `http://orin-nano.home:8085/v1` | `orin-nano` |
| Tier-1 LLM | `http://z170n.home` (port 8080) | `maynard-Z170N-Gaming-5` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` | `agx-orin` |
| RAG API | `http://agx-orin.home:8002` | `agx-orin` |
| Vision | `http://agx-orin.home:8082/v1/chat/completions` | `agx-orin` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` | `orin-nano` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` | `orin-nano` |
| Mapper | `http://orin-nano.home:8003` | `orin-nano` |

The `get_extra_llm_nodes()` function allows dynamic addition of LLM endpoints via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without config changes.

### Infrastructure Profile

`profile_infra.yaml` declares each node's **defined** state (operator intent) and **detected** state (machine-observed reality). Drift between the two is tracked per-node. All three GPU nodes currently show `drift: none`, meaning detected services match defined services exactly.

## Deployment & Wiring

### Ports & systemd Units

Each inference node runs `llama-server` as a systemd service. The port assignments are consistent:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (inventory-defined) |

All services are in `enabled` state, meaning they start on boot. The `agx-orin` node is the most service-dense, hosting the Tier-2 model, the RAG retrieval API, and the Qdrant vector database simultaneously — feasible because the AGX Orin's 30 GB unified memory accommodates the 35B model alongside the vector store.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

The `ai-master` node has no GPU and serves exclusively as the control plane. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while both Jetson nodes and `ai-master` have Docker available.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the conversation history.
5. For knowledge-grounded responses, `raphael-rag` on `agx-orin` queries Qdrant and returns relevant chunks.
6. The selected tier's `llama-server` generates the response.

### Playbooks & Automation

The `_wiki_planner.py` file defines automated wiki generation subjects that watch specific files for changes. Key watch pairs include

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:26 AM EST.*
