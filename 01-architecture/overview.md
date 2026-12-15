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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The infrastructure profile (`profile_infra.yaml`) declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status shows `unreachable` — a drift condition flagged for operator attention.

Additional services on the nodes include:

- **STT** (speech-to-text): `orin-nano` port 8001
- **TTS** (text-to-speech): `orin-nano` port 8880
- **Mapper**: `orin-nano` port 8003
- **Vision** (future): `agx-orin` port 8082

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM endpoints via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without config file edits.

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
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes use **systemd** for service management. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and correlates defined intent against detected reality.

### Node Inventory Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `maynard-Z170N` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin nvgpu |

### Drift Detection

The `profile_infra.yaml` maintains a three-state model per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned work). Drift is computed by comparing defined vs. detected. Currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N` and `orin-nano` show no drift.

### Request Flow

1. Client sends prompt to `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity.
3. `router_triage.py` selects the appropriate tier endpoint.
4. `history_budget.py` trims context to fit the target model's window.
5. For RAG-augmented queries, `raphael-rag` on `agx-orin:8002` retrieves context from Qdrant (`agx-orin:6333`).
6. The selected inference backend (llama-server on the target node) generates the response.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to ground the model's output. |
| **TTLA** | Three-Tier Layered Architecture — the design pattern used here: tier-0 for fast triage, tier-1 for mid-complexity tasks, tier-2 for deep reasoning. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what is actually observed running). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:11 PM EST.*
