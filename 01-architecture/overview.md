# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory, with environment-specific overrides loaded from a `.env` file via `python-dotenv`.

### Model Identifiers

| Tier | Config Variable | Model Path / ID |
|------|----------------|-----------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Service Endpoints

| Service | Host | Port | URL Pattern |
|---------|------|------|-------------|
| Tier-0 Router | `orin-nano` | 8085 | `http://orin-nano.home:8085/v1` |
| Tier-1 LLM | `z170n` | 8080 | `http://z170n.home` |
| Tier-2 LLM | `agx-orin` | 8080 | `http://agx-orin.home:8080/v1` |
| RAG API | `agx-orin` | 8002 | `http://agx-orin.home:8002` |
| Qdrant DB | `agx-orin` | 6333 | (internal) |
| Vision | `agx-orin` | 8082 | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `orin-nano` | 8001 | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `orin-nano` | 8880 | `http://orin-nano.home:8880/v1/audio/speech` |
| Mapper | `orin-nano` | 8003 | `http://orin-nano.home:8003` |

The `config.py` also supports an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects) for dynamically adding inference backends without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** state (operator intent), **detected** state (machine-observed reality), and **future** state (planned work). Drift is calculated by comparing defined vs. detected. All three GPU nodes currently show `drift: none`, meaning the running services match the declared intent exactly.

## Deployment & Wiring

### Systemd Services

Each GPU node runs `llama-server` as a systemd unit:

| Node | Unit Name | Port | Status |
|------|-----------|------|--------|
| `agx-orin` | `llama-server.service` | 8080 | enabled, running |
| `maynard-Z170N-Gaming-5` | `llama-server.service` | 8080 | enabled, running |
| `orin-nano` | (router on 8085) | 8085 | enabled |

On `agx-orin`, two additional systemd services support the RAG pipeline:

- `qdrant.service` — vector database on port 6333
- `raphael-rag.service` — retrieval API on port 8002

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. The control plane (`ai-master`) reaches each tier via hostname resolution (`.home` domain). SSH access uses a configured key path (`SSH_KEY_PATH`) and user (`SSH_USER`, defaults to current user or `ubuntu`).

### Playbooks & Automation

The `lab-runner` toolset includes `_wiki_planner.py`, which defines watch groups for automated documentation updates. Key watch configurations:

- **Architecture overview** watches `profile_user.yaml`, `README.md`, `config.py`
- **RAG & triage** watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`
- **Inference servers** watches `router_triage.py`, `config.py`, `profile_infra.yaml`

The `inventory.json` (updated `2026-12-21`) serves as the single source of truth for node metadata — IP addresses, hardware specs, OS versions, Docker availability, and online/offline status. The `profile_infra.yaml` references this inventory via `${INVENTORY.<hostname>.<field>` variable interpolation.

### Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:21 AM EST.*
