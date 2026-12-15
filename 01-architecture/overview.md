# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference endpoints (each requiring `id` and `url` keys) — parsed by `get_extra_llm_nodes()`. This allows dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml` (in `homelab-iac`), which defines each node's **roles**, **services**, and **drift status**. The three-state model (`defined` / `detected` / `future`) tracks operator intent versus observed reality. For example, `agx-orin` currently shows drift: its defined status is `active` but detected status is `unreachable`.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd unit. The service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (router) | 8085 | llama-server.service |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | qdrant.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |

All three GPU nodes use `systemd` for service management. The `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS on aarch64; `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS on x86_64. Docker is enabled on both Jetsons but disabled on the Z170N desktop (bare-metal inference).

The `ai-master` node (`192.168.1.20`) hosts the `lab-runner` control plane and connects to all tiers via HTTP. It has no GPU and does not run inference directly — it is purely an orchestrator. SSH access uses a configurable `SSH_USER` and key path defined in `config.py`.

The `profile_infra.yaml` file also declares future roles for `agx-orin` including `vision-inference` and `ml-offload`, with a planned `vision-model` service on-demand. The `VISION_URL` in config already points to `agx-orin.home:8082`, indicating the vision endpoint is pre-wired but not yet active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. Limited and non-expandable on most consumer cards, making it the primary constraint for model size. |
| **Asymmetric architecture** | A design where each tier has a different capacity/role rather than identical replicas. Here, tiers differ in model size and hardware capability. |
| **Control plane** | The orchestration layer that decides which node handles a request. In this homelab, `lab-runner` on `ai-master` is the control plane. |
| **Capability gating** | A decision step that evaluates whether a prompt is simple enough for Tier-0 or needs escalation to a larger model. |
| **Router triage** | Classifying incoming prompts by complexity and dispatching them to the appropriate inference backend. |
| **History budget** | Managing how much conversation context (token history) is allocated per tier, preventing context overflow on smaller models. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to ground the model's response in known facts. |
| **Qdrant** | An open-source vector database used here to store embeddings for the R

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:08 PM EST.*
