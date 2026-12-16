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
|----------|----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). Its current drift status is `present` — the node is defined as active but detected as unreachable (last seen offline 2026-12-11).

`maynard-Z170N-Gaming-5` shows **no drift**: its defined and detected states both confirm `tier-1-fast-tactician` running `qwen2.5-coder-7b` on port 8080.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` endpoint. The `lab-runner` control plane on `ai-master` calls these URLs directly — no reverse proxy or service mesh is involved.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node also has a **future** planned service (`vision-model`) in on-demand state, not yet deployed.

### Playbooks & IaC

The `homelab-iac` repository drives configuration through Ansible playbooks. The `inventory.json` file is the single source of truth for node metadata (hostname, IP, hardware specs, status). The `profile_infra.yaml` references inventory values via `${INVENTORY.<node>.<field>}` interpolation, keeping hardware specs DRY.

The `lab-runner` itself is not containerized on `ai-master` despite Docker being available — it runs as a Python application with direct systemd management. The `orin-nano` and `agx-orin` nodes have Docker enabled for auxiliary workloads, while `maynard-Z170N-Gaming-5` runs bare-metal inference without Docker.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity.
3. `router_triage.py` selects the target tier.
4. `history_budget.py` allocates context window space.
5. If RAG is needed, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`).
6. The request is dispatched to the selected tier's `/v1/chat/completions` endpoint.
7. The response returns through `lab-runner` to the caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for quantized large language models designed for use with `llama.cpp` and compatible servers. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for large memory savings. |
| **MoE (Mixture of Experts)** | An architecture (used by Qwen4-35B-A3B) where only a subset of parameters activates per token, reducing compute despite large total size. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used here to store and query embeddings for

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:58 PM EST.*
