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

All model paths, host addresses, and service URLs are centralized in `config.py` (with a `.env` override file). Key configuration variables:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs. It uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Each node's `status.drift` field reports whether defined and detected states agree. Currently all three AI nodes report `drift: none`.

The `inventory.json` file provides the live node registry with IP addresses, hardware specs, OS versions, and online/offline status. It is the source of truth for IP resolution via `${INVENTORY.<hostname>.ip}` template variables used throughout `profile_infra.yaml`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | `qdrant.service` |

All three nodes use **systemd** as their init system. The `llama-server.service` units are `enabled` (start on boot) and `running` on both `maynard-Z170N-Gaming-5` and `agx-orin`. The `raphael-rag.service` and `qdrant.service` on `agx-orin` are similarly enabled and running.

### Model Loading

The detected loaded models confirm correct tier assignment:

- **`agx-orin`** port 8080 → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF, quantized to IQ4_XS)
- **`maynard-Z170N-Gaming-5`** port 8080 → `qwen2.5-coder-7b`

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) for relevant embeddings.

### Infrastructure as Code

The `homelab-iac` repository contains `profile_infra.yaml` and `inventory.json`. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`, `README.md`) and triggers wiki regeneration when changes are detected. Ansible playbooks manage service deployment across nodes, with SSH access configured via `SSH_USER` and `SSH_KEY_PATH` in `config.py`.

### Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `maynard-Z170N` (`

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:41 AM EST.*
