# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX](/glossary#agx) Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model on AGX Orin |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model on GTX 1080 Ti |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model on Orin NX |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is tracked as the difference between defined intent and detected reality. All three GPU nodes currently show `drift: none`, meaning declared and actual states are in sync.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin nvgpu |

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The control plane on `ai-master` reaches them over the LAN:

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

All services on `agx-orin` and `maynard-Z170N-Gaming-5` are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state.

### Systemd & Init

All three GPU nodes and `ai-master` use **systemd** as their init system. The Jetson nodes run Ubuntu 22.04.5 LTS; the x86 nodes run Ubuntu 26.04.1 LTS. Docker is available on `orin-nano`, `agx-orin`, and `ai-master` but is not used for inference — `llama-server` runs bare-metal on all GPU nodes.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-discovered node metadata) and `profile_infra.yaml` (operator-declared intent). The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers documentation regeneration when changes are detected. Playbooks reference `profile_infra.yaml` for node targeting and service state assertions.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task and selects the appropriate backend URL from `config.py`.
4. `history_budget.py` trims context to fit the target model's window.
5. For knowledge-intensive tasks, `raphael-rag` on `agx-orin` queries Qdrant for relevant chunks before inference.
6. The response returns through the control plane to the caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated GPU memory;

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:45 AM EST.*
