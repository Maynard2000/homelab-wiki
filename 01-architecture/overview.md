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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment variables (loaded via `.env`) override defaults, making the system portable across environments.

### Key Configuration Variables

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models** with drift detection. For example, `agx-orin` is declared with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected state confirms `llama-server` running on port 8080 with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The profile tracks three states:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

This tri-state model means the wiki planner and drift calculator can distinguish between "not yet deployed" and "unexpectedly missing."

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | qdrant.service |

All three inference backends expose an OpenAI-compatible `/v1/chat/completions` API, allowing `router_triage.py` to treat them uniformly.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. The request is forwarded to the selected backend's `/v1` endpoint.
6. For knowledge-intensive tasks, `raphael-rag` (port 8002 on `agx-orin`) queries Qdrant (port 6333) and injects retrieved context before inference.

### Systemd & Playbooks

All GPU nodes use `systemd` as their init system. The `llama-server.service` units are declared as `enabled` in `profile_infra.yaml`, ensuring they start on boot. The `raphael-rag.service` and `qdrant.service` on `agx-orin` follow the same pattern. Infrastructure-as-Code playbooks in `homelab-iac` reference `inventory.json` as the source of truth for node addresses, and `profile_infra.yaml` for role and service declarations. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation regeneration when changes are detected.

### Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:44 PM EST.*
