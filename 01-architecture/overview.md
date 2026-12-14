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
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). Currently `agx-orin` shows drift — defined as `active` but detected as `unreachable`.

`maynard-Z170N-Gaming-5` is defined and detected as `active` with no drift, running `qwen2.5-coder-7b` on port 8080.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each with `id` and `url`), parsed by `get_extra_llm_nodes()` in `config.py`, allowing dynamic scaling without code changes.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |

All inference services run as **systemd units** on their respective nodes. The `profile_infra.yaml` declares each unit's state as `enabled`, ensuring they start on boot.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the prompt.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window tokens for the chosen model.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin` queries Qdrant and returns relevant chunks.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-defined intent). Drift is calculated by comparing `defined` vs. `detected` states. The `_wiki_planner.py` tool in `lab-runner/tools/` generates wiki pages by querying RAG against canonical files including `config.py`, `inventory.json`, and `profile_infra.yaml`.

### SSH & Access

All nodes are accessed via SSH using `SSH_USER` (defaults to current user or `ubuntu`) and a configured `SSH_KEY_PATH`. Hostnames resolve via `.home` mDNS/DNS (e.g., `orin-nano.home`, `z170n.home`, `agx-orin.home`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to ground LLM responses. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **GGUF** | A model file format optimized for `llama.cpp` inference, supporting quantization and memory-mapped loading. |
| **mDNS** | Multicast DNS — a protocol (e.g., Avahi) that resolves `.home` hostnames on

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:05 PM EST.*
