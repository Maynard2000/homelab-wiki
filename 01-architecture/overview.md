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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` provides machine-observed reality — hardware specs, OS, IP, and online status — refreshed by discovery probes.

Additional services on the Orin NX include STT (port 8001), TTS (port 8880), and the network mapper (port 8003), making `orin-nano` a multi-service edge node beyond just inference.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service** (`llama-server.service`), bound to port 8080 on its respective node. The Tier-2 model on `agx-orin` is a multi-part GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), split across shards for the 30 GB unified memory envelope.

**Service map by node:**

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

The `lab-runner` on `ai-master` reaches each tier via these URLs. The `router_triage.py` script classifies prompts and selects the appropriate backend — Tier-0 for simple queries, Tier-1 for code tasks, Tier-2 for complex reasoning. The `capability_gate.py` acts as a pre-filter, ensuring Tier-0 can handle a request before it reaches the router.

**Drift detection:** `profile_infra.yaml` tracks drift between defined and detected states. Currently, `agx-orin` shows `drift: present` with status `unreachable` (last seen 2026-12-11), while `maynard-Z170N-Gaming-5` and `orin-nano` show `drift: none` with active status. The IaC repo at `~/homelab-iac` uses `inventory.json` as the source of truth for node addresses and hardware specs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and retrieving embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response, to ground answers in real data. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is the smallest/fastest model for triage, Tier-1 is mid-range for coding, Tier-2 is the largest for deep reasoning. |
| **Asymmetric** | Each tier uses different hardware and model sizes — not identical replicas. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Capability gate** | A pre-check that determines if Tier-0 can handle a request without escalation. |
| **Drift** | A mismatch between the *defined* desired state (in YAML) and the *detected* actual state (from probes). |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:06 PM EST.*
