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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model identifier |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model identifier |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's defined roles, services, and drift status. The inventory (`inventory.json`) provides the authoritative IP-to-hostname mapping and hardware specs. Both files use a three-state semantics model: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations).

The wiki planner (`_wiki_planner.py`) watches key files and triggers regeneration when sources change. It maps wiki slugs to RAG queries and file watches — for example, the architecture overview watches `profile_infra.yaml`, `config.py`, and `inventory.json`.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd service. The port and service assignments per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | — |

All three inference services are in `enabled` state and detected as `running` with zero drift. The AGX Orin additionally hosts a vision endpoint (port 8082, planned as on-demand).

The control plane on `ai-master` communicates with each tier over the LAN using the URLs defined in `config.py`. The router on `orin-nano` (port 8085) serves as the entry point for incoming requests; `router_triage.py` on `ai-master` classifies prompts and forwards them to the appropriate backend. Speech-to-text (port 8001) and text-to-speech (port 8880) also run on `orin-nano`.

The `profile_infra.yaml` file references the IaC repo at `~/homelab-iac` and uses variable interpolation (e.g., `${INVENTORY.agx-orin.ip}`) to keep a single source of truth. Ansible playbooks in the IaC repo handle provisioning and service deployment across nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into the prompt context. |
| **Triage** | Quickly classifying a request to decide which tier or handler should process it. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in infrastructure state. |
| **Control plane** | The orchestration layer that routes, gates, and manages requests without performing inference itself. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files rather than manual setup. |
| **systemd** | The init system and service manager on most Linux distributions; manages unit files that define how services start. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:21 AM EST.*
