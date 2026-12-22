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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`.

### Model Identifiers

Each tier's model is defined as a constant in `config.py`:

| Constant | Model File / Identifier |
|----------|------------------------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) |

The Tier-2 model uses a **multi-part GGUF** split across two shards (`00001-of-00002`), stored under `/opt/models/UD-IQ4_XS/` on `agx-orin`. The Tier-0 model is a single Q4_K_M quantized file at `/opt/models/`.

### Service Endpoints

`config.py` defines URL constants for every service in the architecture:

| Service | URL Pattern | Node |
|---------|-------------|------|
| Tier-0 Router | `http://orin-nano.home:8085/v1` | `orin-nano` |
| Tier-1 LLM | `http://z170n.home` (via `Z170N_LLM_URL`) | `maynard-Z170N-Gaming-5` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` | `agx-orin` |
| RAG API | `http://agx-orin.home:8002` | `agx-orin` |
| Vision | `http://agx-orin.home:8082/v1/chat/completions` | `agx-orin` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` | `orin-nano` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` | `orin-nano` |
| Mapper | `http://orin-nano.home:8003` | `orin-nano` |

The `ROUTER_URL` points to `orin-nano:8085`, meaning the Tier-0 node also hosts the **router endpoint** that receives incoming requests before triage. The `Z170N_LLM_URL` uses a hostname (`z170n.home`) rather than a port-qualified URL, suggesting a reverse proxy or default port 80 configuration on the Tier-1 node.

### Infrastructure Profile

`profile_infra.yaml` declares each node's **defined** vs. **detected** state, enabling drift detection. All three GPU nodes show `drift: none`, meaning the running services match the declared intent. The profile tracks:

- **Roles**: e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`, `edge-ai-worker`
- **Services**: name, port, [systemd](/glossary#systemd) unit, and state (enabled/running)
- **Loaded models**: confirmed by detection (e.g., `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`)
- **Future roles**: planned but not yet active (e.g., `vision-inference`, `ml-offload` on `agx-orin`)

### Extra LLM Nodes

`config.py` includes a `get_extra_llm_nodes()` function that reads an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects). This allows dynamic registration of additional inference endpoints without modifying core configuration — useful for temporary or experimental nodes.

## Deployment & Wiring

### Ports & systemd Units

Each GPU node runs `llama-server` as a systemd service. The port and unit assignments per `profile_infra.yaml`:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (inventory-defined) |

All services on `agx-orin` are `enabled` and `running`. The Tier-1 node also runs on port 8080 (detected), consistent with a direct `llama-server` bind.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | Orin NX (aarch64) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` | AGX Orin (aarch64) | 30 GB | Orin (nvgpu) |

The `ai-master` node has no GPU and serves exclusively as the

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:03 PM EST.*
