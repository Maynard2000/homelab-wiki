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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables and their defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node shows zero drift — its defined and detected states match perfectly.

Additional services beyond the core three tiers include:

- **STT** (speech-to-text) on `orin-nano` port 8001
- **TTS** (text-to-speech) on `orin-nano` port 8880
- **Mapper** on `orin-nano` port 8003
- **Vision** endpoint on `agx-orin` port 8082 (future role)

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

## Deployment & Wiring

### Ports & Service Map

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT | 8001 | systemd |
| `orin-nano` | TTS | 8880 | systemd |
| `orin-nano` | Mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All inference servers run as **systemd** units. The `profile_infra.yaml` declares each service's state as `enabled`, meaning they start on boot. The `maynard-Z170N-Gaming-5` node runs bare-metal (no Docker), while `orin-nano` and `agx-orin` both have Docker available but run inference natively for maximum GPU access.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context window space so the model doesn't overflow its VRAM budget.
5. The request is forwarded to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-intensive queries, `raphael-rag` on `agx-orin` (port 8002) queries Qdrant (port 6333) and injects retrieved context before inference.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative source of truth for node roles and services. The `inventory.json` file provides machine-discovered facts (IP, OS, hardware specs, last-seen timestamps). Drift is calculated by comparing `defined` vs. `detected` states — any mismatch triggers a `drift: present` flag, alerting the operator that a node has diverged from its intended configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip, separate from system RAM. The scarcest resource in AI inference. |
| **GGUF** | A file format for storing quantized (compressed) language models, used by llama.cpp. |
| **llama-server** | The HTTP server built into llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings (numerical representations of text). |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a database and injected into the prompt before the LLM generates a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-S

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:11 PM EST.*
