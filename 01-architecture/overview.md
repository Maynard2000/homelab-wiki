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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The file also tracks **detected** vs. **defined** state to surface configuration drift — currently `agx-orin` shows drift because it is unreachable.

An `inventory.json` file provides machine-observed hardware facts (hostname, IP, RAM, GPU, OS, Docker availability) refreshed by discovery. The `lab-runner` reads this inventory to resolve hostnames and capabilities at runtime.

## Deployment & Wiring

### Ports & Service Map

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0 LLM) | 8085 | — |
| `orin-nano` | STT (speech-to-text) | 8001 | — |
| `orin-nano` | TTS (text-to-speech) | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API, allowing `router_triage.py` to dispatch requests uniformly regardless of tier.

### Systemd & Service Management

Each GPU node runs its inference server as a **systemd** service. On `maynard-Z170N-Gaming-5`, `llama-server.service` is enabled and detected as running with model `qwen2.5-coder-7b` on port 8080. On `agx-orin`, three services are defined and enabled: `llama-server.service` (port 8080, loaded model `Qwen4-35B-A3B-UD-IQ4_XS`), `raphael-rag.service` (port 8002), and `qdrant.service` (port 6333).

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative intent document. It uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing defined vs. detected states. The `lab-runner` consumes both `inventory.json` and `profile_infra.yaml` to make routing decisions and to surface infrastructure health.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context window space for the chosen model.
5. The request is forwarded to the appropriate `llama-server` endpoint (Tier-0 on port 8085, Tier-1 on port 8080, or Tier-2 on port 8080).
6. For knowledge-intensive queries, `raphael-rag` on `agx-orin` retrieves context from Qdrant before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to load model weights and run inference. |
| **TTLA / TLA** | Three-Letter Acronym — shorthand like "RAG" or "GPU". |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt before the L

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:41 AM EST.*
