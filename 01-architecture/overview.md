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

All model paths, host addresses, and service URLs are centralized in `config.py` with `.env` overrides. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is calculated by comparing the two. All three GPU nodes currently show `drift: none`, meaning declared intent matches running reality.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The control plane on `ai-master` reaches them over the LAN.

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-0) | `orin-nano` | 8085 | `llama-server.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant | `agx-orin` | 6333 | `qdrant.service` |
| STT (speech-to-text) | `orin-nano` | 8001 | — |
| TTS (text-to-speech) | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

All services on `agx-orin` and `orin-nano` are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state.

### Systemd & Init

All three GPU nodes and `ai-master` use **systemd** as their init system. The Jetson nodes run Ubuntu 22.04.5 LTS; the x86 nodes run Ubuntu 26.04.1 LTS. Docker is available on `orin-nano`, `agx-orin`, and `ai-master` but the inference servers run bare-metal (no containerization) for direct GPU access.

### Playbooks & IaC

The `homelab-iac` repository contains:

- **`inventory.json`** — canonical node registry with IP, hardware specs, OS, and last-seen timestamps.
- **`profile_infra.yaml`** — declarative intent for each node's roles, services, and expected state.
- **`lab-runner/`** — the control plane codebase including `config.py`, `router_triage.py`, `capability_gate.py`, `history_budget.py`, and `runner.py`.

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. For knowledge-heavy prompts, `raphael-rag` on `agx-orin` queries Qdrant and injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:18 PM EST.*
