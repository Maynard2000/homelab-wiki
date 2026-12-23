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

All model paths, host addresses, and port assignments are centralized in `config.py` with environment-variable overrides via `.env`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. It uses a three-state semantics model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Each node's `status.drift` field reports `none` when defined and detected states match — currently all three GPU nodes report zero drift.

The `inventory.json` file provides the live hardware snapshot (IP, RAM, GPU, OS, Docker availability) used by Ansible playbooks and the wiki planner. It is updated by a discovery process and serves as the single source of truth for node addressing.

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All services on `agx-orin` are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. The Tier-2 model loaded on `agx-orin` is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a two-part GGUF split).

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS (aarch64), while `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS (x86_64). Docker is available on both Jetsons but not on the Z170N desktop — inference there runs bare-metal.

### Playbooks & IaC

The `homelab-iac` repository contains Ansible playbooks driven by `inventory.json`. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation regeneration when they change. Playbook subjects include:

- **Architecture overview** — goals, VRAM isolation, control plane design.
- **RAG and triage** — capability gate, context budget, Qdrant embeddings, `sync_rag`.
- **Inference server deep-dive** — llama-server configuration per tier, model loading, port assignments.

The `lab-runner` itself is configured via `.env` on `ai-master`, with SSH access to all nodes using a dedicated key (`SSH_KEY_PATH`). The `SSH_USER` defaults to the current user or `ubuntu`.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-heavy prompts, `raphael-rag` queries Qdrant and injects retrieved context before inference.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to store model weights and activations during inference. |
| **AGX** | NVIDIA's product line for high-performance embedded AI modules (Jetson AGX Orin). |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **RAG**

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:07 PM EST.*
