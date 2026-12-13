# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from NVIDIA Jetson modules to a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a `llama-server` instance exposing an OpenAI-compatible API on port **8080**. The model identifiers are defined in `config.py`:

| Node | Env Var | Model Path / ID |
|------|---------|-----------------|
| `orin-nano` | `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `agx-orin` | `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) |

The Tier-2 model uses a **UD-IQ4_XS** quantization split across two files (`00001-of-00002.gguf`), reflecting the need to fit a 35B-parameter MoE model into the AGX Orin's 30 GB unified memory budget.

### Control Plane URLs

The `lab-runner` resolves backends via environment variables:

| Variable | Default Target | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `orin-nano:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `maynard:103:8080/v1` | Tier-1 inference |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` | Tier-2 inference |
| `RAG_URL` | `agx-orin:8002` | RAG retrieval |
| `VISION_URL` | `agx-orin:8082` | Vision model (future) |

Additional services on `orin-nano` include **STT** (speech-to-text, port 8001), **TTS** (text-to-speech, port 8880), and **mapper** (port 8003).

### Infrastructure Profile

`profile_infra.yaml` declares each node's roles, services, and drift status. All three inference nodes report **zero drift** — defined state matches detected state. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard`) are tracked but excluded from drift calculations.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | — |

All services run under **systemd** and are marked `enabled` (start on boot). The `agx-orin` additionally runs Docker for containerized workloads.

### Request Flow

1. A prompt arrives at the `lab-runner` control plane.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task (coding, reasoning, general) and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window tokens so the selected tier's model isn't overloaded.
5. If domain knowledge is needed, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt.
6. The response streams back through the control plane to the caller.

### Playbooks & IaC

The `homelab-iac` repository maintains `inventory.json` (machine-observed state) and `profile_infra.yaml` (operator-defined intent). The `_wiki_planner.py` tool watches key files (`config.py`, `router_triage.py`, `profile_infra.yaml`) and triggers RAG-backed wiki regeneration when architecture-relevant changes are detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters activates per token, allowing large total sizes with smaller active compute. |
| **GGUF** | A file format for storing quantized LLM weights, used by llama.cpp and llama-server. |
| **UD-IQ4_XS** | A specific ultra-dense 4-bit quantization scheme producing very compact model files. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground the model's answer. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that serves GGUF models via an OpenAI-compatible API. |
| **IaC** | Infrastructure as Code — managing server configuration declaratively in version-controlled files. |
| **Drift** | The difference between declared (desired) state and detected (actual) state of a system. |
| **Control Plane** | The orchestration layer that routes, gates, and budgets requests before they hit inference backends. |
| **Tier-0 / Tier-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:28 PM EST.*
